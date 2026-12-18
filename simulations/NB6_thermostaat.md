# NB 6: Thermostaat

```{warning}
Vergeet niet naar main te gaan, te pullen, een nieuwe branch te maken vanaf main en daarin verder te werken!
```

In het vorige werkblad heb je gezien hoe een gas zich gedraagt in een zuiger waarbinnen wordt voldaan aan de wet van behoud van energie.
In dat geval geldt $p \propto \alpha V^{-k}$, waarbij $k$ een exponent is die wordt bepaald door de vrijheidsgraden van het gas - in onze simulatie simuleren we mono-atomaire gassen in 2D. 

We hadden kunnen denken dat we de ideale gaswet zouden kunnen gebruiken.
Echter, de temperatuur van het gas verandert door de werking van de zuiger - deze verricht arbeid. 

Arbeid uitgevoerd door (of op) het gas is een belangrijke interactie van het systeem met de omgeving. Uitwisseling van energie (toevoegen of afvoeren van warmte) is een tweede uitbreiding.
In deze simulatie onderzoeken we die uitbreiding waarbij we warmte aan- en afvoeren uit het controlevolume.
Op die manier kunnen we ook isotherme simulaties doen.

Eerst herhalen we de nodige ingrediënten:

- klasse voor het deeltje met bijbehorende functies
- variabelen en randcondities van controle volume
- functies voor een lijst deeltjes

Daarna voegen we de code toe voor het warmtecontact:

- introduceren thermostaat

En vervolgens
- bestuderen isotherm proces

## Laden van eerdere code

De pakketten van Python en de constanten voor de simulatie. Hierbij is de snelheid van de zuiger verder verlaagd.

% ```{exercise} constanten
% :label: ex-thermostat-01
% Neem de constanten die je in het vorige werkblad hebt gekozen hieronder over.
% ```


```python tags=["NB6_1"]
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.animation import FuncAnimation
from scipy.optimize import curve_fit

BOX_SIZE_0 = 10              # Hoogte en lengte startvolume in nm
N = 40                       # Aantal deeltjes
V_0 = 0.4                    # Startsnelheid van deeltjes in nm per ps
RADIUS = 0.3                 # Straal van moleculen in nm
DT = 0.1 * RADIUS / V_0      # Tijdstap in ps (kort om geen botsing te missen)
V_PISTON_0 = -0.02 * V_0      # Startsnelheid van zuiger 
# (negatief betekent zowel links als rechts naar binnen gericht)
k_B = 1.38E-23

# eenheden (zelfde als NB5): massa 1 = N2-molecuul, snelheid in nm/ps = 1000 m/s
M_UNIT = 28 * 1.66e-27       # kg
E_UNIT = M_UNIT * 1e3**2     # J per energie-eenheid van de simulatie
```

De klasse voor het gasmolecuul met de interacties:

```python tags=["NB6_2"]
class ParticleClass:
    def __init__(self, m, v, r, R):
        """ maakt een deeltje (constructor) """
        self.m = m                         
        self.v = np.array(v, dtype=float)  
        self.r = np.array(r, dtype=float)  
        self.R = R

    def update_position(self):
        """ verandert positie voor één tijdstap """
        self.r += self.v * DT 
            
    @property
    def momentum(self):
        return self.m * self.v
    
    @property
    def kin_energy(self):
        return 1/2 * self.m * np.dot(self.v, self.v)
    
def collide_detection(p1: ParticleClass, p2: ParticleClass) -> bool:
    """ Geeft TRUE als de deeltjes overlappen """
    return np.linalg.norm(p1.r - p2.r) < (p1.R + p2.R)


def particle_collision(p1: ParticleClass, p2: ParticleClass):
    """ past snelheden aan uitgaande van overlap """
    m1, m2 = p1.m, p2.m
    delta_r = p1.r - p2.r
    delta_v = p1.v - p2.v
    dot_product = np.dot(delta_r, delta_v)
    # Als deeltjes van elkaar weg bewegen dan geen botsing
    if dot_product >= 0: # '='-teken voorkomt ook problemen als delta_r == \vec{0}
        return
    distance_squared = np.dot(delta_r, delta_r) 
    # Botsing oplossen volgens elastische botsing in 2D
    p1.v -= 2 * m2 / (m1 + m2) * dot_product / distance_squared * delta_r
    p2.v += 2 * m1 / (m1 + m2) * dot_product / distance_squared * delta_r
```

Voor de botsingen met de wanden moeten we nu de functies gebruiken zoals je die in notebook 5 hebt ontwikkeld.

```{exercise} functies
:label: ex-thermostat-01
Neem de functie die je in het vorige werkblad hebt geprogrammeerd voor `left_right_colission`over in onderstaande code:
```

```python tags=["NB6_3"]
def top_down_collision(particle: ParticleClass):
    global impulse_outward, box_height
    if abs(particle.r[1]) + particle.R > box_height / 2:
        particle.r[1] = np.sign(particle.r[1]) * (box_height/2 - particle.R)
        impulse_outward += abs(particle.momentum[1]) * 2
        particle.v[1] *= -1

def left_right_collision(particle: ParticleClass):
    """ verzorgen van botsingen met wand links en rechts, die als zuiger kunnen bewegen """
    global box_length, v_piston, impulse_outward, work
    # zelfde als NB5: bewegende wand, arbeid door het gas dW = v_piston * stoot
    if particle.r[0] > box_length/2 - particle.R:
        particle.r[0] = box_length/2 - particle.R
        if particle.v[0] > v_piston:
            v_oud = particle.v[0]
            particle.v[0] = 2 * v_piston - v_oud
            stoot = particle.m * (v_oud - particle.v[0])
            impulse_outward += stoot
            work += v_piston * stoot
    elif particle.r[0] < -box_length/2 + particle.R:
        particle.r[0] = -box_length/2 + particle.R
        if particle.v[0] < -v_piston:
            v_oud = particle.v[0]
            particle.v[0] = -2 * v_piston - v_oud
            stoot = particle.m * (particle.v[0] - v_oud)
            impulse_outward += stoot
            work += v_piston * stoot

def create_particles(particles):
    """ leegmaken en opnieuw aanmaken van deeltjes in lijst (uit NB5) """
    global box_length, box_height
    particles.clear()
    for _ in range(N):
        vx = np.random.uniform(-V_0, V_0)
        vy = np.random.choice([-1, 1]) * np.sqrt(V_0**2 - vx**2)
        x = np.random.uniform(-box_length/2 + RADIUS, box_length/2 - RADIUS)
        y = np.random.uniform(-box_height/2 + RADIUS, box_height/2 - RADIUS)
        particles.append(ParticleClass(m=1.0, v=[vx, vy], r=[x, y], R=RADIUS))

def temperature(particles) -> float:
    """ temperatuur in K: 2D, f=2, dus kT = <Ekin> """
    return np.mean([p.kin_energy for p in particles]) * E_UNIT / k_B
        
def handle_collisions(particles):
    """ alle onderlinge botsingen afhandelen voor deeltjes in lijst """
    num_particles = len(particles)
    for i in range(num_particles):
        for j in range(i+1, num_particles):
            if collide_detection(particles[i], particles[j]):
                particle_collision(particles[i], particles[j])

def handle_walls(particles):
    """ botsing met wanden controleren voor alle deeltjes in lijst en gemiddeld bepaling druk """
    global pressure, impulse_outward, box_height, box_length   # om pressure buiten de functie te kunnen gebruiken
    impulse_outward = 0.0
    for p in particles:
        left_right_collision(p)
        top_down_collision(p)    
    pressure = 0.95 * pressure + 0.05 * impulse_outward / ((2 * box_length + 2 * box_height) * DT) 
    
def take_time_step(particles):
    """ zet tijdstap voor een lijst deeltjes en verwerk alle botsingen onderling en met wanden """
    global box_length, v_piston
    box_length += 2 * v_piston * DT # zowel links als rechts zuiger
    for p in particles:
        p.update_position()
    handle_collisions(particles)
    handle_walls(particles)  

```

## Test code

Voordat we de code aanpassen controleren we eerst of alles het doet. Hiervoor maken we zowel een $P,V$-diagram als een $T,V$-diagram (met als toevoeging een $P,T$-diagram) tijdens de werking van de zuiger. Let op! De eenheden van deze grafiek kunnen niet kloppen omdat er niet in verrekend zit welke constanten jij hebt gekozen. 

```python tags=["NB6_4"]
stepcount = 4000
particles = []
volumes = np.zeros(stepcount, dtype=float)
pressures = np.zeros(stepcount, dtype=float)
temperatures = np.zeros(stepcount, dtype=float)
# times = np.linspace(1, 100, 100)

pressure = 0.0
work = 0.0
box_height = BOX_SIZE_0
box_length = BOX_SIZE_0         # zetten zuiger terug
v_piston = V_PISTON_0
create_particles(particles)     # resetten deeltjes 
for i in range(stepcount):
    take_time_step(particles)
    volumes[i] = box_length * box_height
    pressures[i] = pressure * 28 * 1.7E-27 * 1E24
    temperatures[i] = temperature(particles)

fig, (ax1, ax2, ax3) = plt.subplots(1, 3, figsize=(12, 3))
ax1.set_xlabel('Volume')
ax1.set_ylabel('Pressure')
ax2.set_xlabel('Volume')
ax2.set_ylabel('Temperature')
ax3.set_xlabel('Pressure')
ax3.set_ylabel('Temperature')

fig.tight_layout

ax1.plot(volumes, pressures, '-r')
ax2.plot(volumes, temperatures, '-b')
ax3.plot(pressures, temperatures, 'r--')
plt.subplots_adjust(wspace=0.3)      # afstand tussen subplots
plt.show()
```

Alles alle code netjes is overgenomen, dan zien we de druk, $P \propto V^{-k}$, met een exponent $k > 1$. In het vorige notebook hebben we gezien dat dit komt doordat de zuiger arbeid verricht op het gas en de temperatuur daardoor verhoogt. 

Maar wat gebeurt er wanneer we de temperatuur van het gas constant houden? Als we dat doen kunnen we controleren of de druk inderdaad invers proportioneel is met het volume, zoals de gaswet voorschrijft. 


## De thermostaat

In de werkelijkheid is de temperatuur van de wand bepaald door de amplitude van de trillingen van de deeltjes waaruit de wand bestaat.
De wederzijdse overdracht van de energie van die trillingen naar de kinetische energie van de gasmoleculen bepaalt het thermische contact tussen de wanden van het volume en het gas.
In ons model bestaat de wand echter helemaal niet uit deeltjes maar hebben we een denkbeeldige lijn getrokken in de ruimte.
We moeten daarom een wiskundige methode toepassen om de temperatuur van het gas te beïnvloeden. 

Er zijn in de literatuur verschillende van dit soort methodes bedacht.
Zo'n methode wordt een 'thermostaat' genoemd.
Elk van die type trucs hebben hun voor- en nadelen.
In ons geval houden we het simpel: Op het moment dat een gasmolecuul botst met de wand, dan schalen we de snelheid van dit molecuul met (de wortel van) de verhouding tussen de veronderstelde temperatuur van de wand en de gemiddelde temperatuur die het gas op dat moment heeft:

$$
  v_{\text{na}} = \sqrt{ \frac{T_{\text{wand}}} {T_{\text{gas}}} }v_{\text{voor}}
$$

Voor het gemak houden we de linker en rechter wand van het volume als zuiger en maken we het thermische contact aan de onder- en bovenwand.


```{exercise} code thermostaat
:label: ex-thermostat-03
Hieronder vind je een groot deel van de code voor de botsing van de deeltjes met de onder- en bovenwand. 
De functie is nu gesplitst in een apart deel voor de twee wanden apart om het makkelijker te maken met de plus- en mintekens. 
Voeg de code toe die de snelheid van het deeltje berekent ten gevolge van de thermostaat, zoals hierboven staat uitgelegd. De temperatuur van de wand is in deze functie gegeven door de variabele `set_temp`. Als deze een positieve waarde is, dan staat de thermostaat aan en moet de snelheid van de deeltjes na botsing correct worden geschaald. Als deze waarde negatief is, staat de thermostaat uit en blijft de absolute waarde van de snelheid contstant. 
Bereken hierna ook de totale stoot (`impulse-outward`) en de warmte (`heat`). 
Let op dat het teken van de warmte correct is. Warmte is positief als het stroomt van de omgeving naar het systeem.
Doe dit voor beide wanden.
```



```python tags=["NB6_5"]
def top_down_collision(particle: ParticleClass) -> None:
    """ verzorgen van botsingen met wand boven en onder, die als thermostaat kunnen werken """
    global box_height, set_temp, impulse_outward, heat
    if particle.r[1] > box_height/2 - particle.R:
        v_voor = particle.v
        kin_voor = particle.kin_energy
        particle.r[1] = box_height/2 - particle.R
        particle.v[1] *= -1
        vy_in = abs(particle.v[1])                       # snelheid naar de wand toe
        if set_temp > 0:                                 # thermostaat aan: schalen
            particle.v *= np.sqrt(set_temp / temperature(particles))
        impulse_outward += particle.m * (vy_in + abs(particle.v[1]))
        heat += particle.kin_energy - kin_voor           # > 0: warmte het gas in
    elif particle.r[1] < -box_height/2 + particle.R:
        v_voor = particle.v
        kin_voor = particle.kin_energy
        particle.r[1] = -box_height/2 + particle.R
        particle.v[1] *= -1
        vy_in = abs(particle.v[1])
        if set_temp > 0:
            particle.v *= np.sqrt(set_temp / temperature(particles))
        impulse_outward += particle.m * (vy_in + abs(particle.v[1]))
        heat += particle.kin_energy - kin_voor
```

Met deze nieuwe definitie van de functies, draaien we een simulatie waarin we zowel de temperatuur als de druk plotten als functie van het volume.

```{warning}
Deze simulatie bevat vanwege de tragere zuiger een veel groter aantal tijdstappen .
Daarom zal deze simulatie ook langer duren.
Maak je geen zorgen als het een minuut duurt om de berekening te voltooien.
```

Om verdere belasting van de processor tot een minimum te beperken, berekent deze simulatie ook alvast de totale warmte $Q$ en de totale arbeid $W$ tijdens het proces.
Deze worden opgeslagen in de arrays `heats` en `works`.
We zullen de resultaten van deze simulatie voor een aantal vervolgstappen gebruiken. 

```python tags=["NB6_6"]
particles = []
N_steps = 5000
volumes = np.zeros(N_steps, dtype=float)
pressures = np.zeros(N_steps, dtype=float)
temperatures = np.zeros(N_steps, dtype=float)
heats = np.zeros(N_steps, dtype=float)
works = np.zeros(N_steps, dtype=float)

pressure = 0.0
work = 0.0
heat = 0.0
box_height = BOX_SIZE_0
box_length = BOX_SIZE_0         # zetten zuiger terug
v_piston = V_PISTON_0
create_particles(particles)     # resetten deeltjes 
set_temp = temperature(particles)

for i in range(N_steps):
    take_time_step(particles)
    volumes[i] = box_length * box_height
    pressures[i] = pressure
    temperatures[i] = temperature(particles)
    heats[i] = heat
    works[i] = work
    if i%500==0:
        print(i)


fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(9, 3))
ax1.set_xlabel('Volume')
ax1.set_ylabel('Pressure')
ax2.set_xlabel('Volume')
ax2.set_ylabel('Temperature')
fig.tight_layout

ax1.plot(volumes, pressures, '-r')
ax2.plot(volumes, temperatures, '-b')

plt.subplots_adjust(wspace=0.3)   
plt.show()
```

```{exercise} fit P,V-diagram
:label: ex-thermostat-04
Maak een fit van het $(P,V)$-diagram uit de laatste simulatie.
(Maak dus niet een nieuwe simulatie, maar gebruik de gegevens van de vorige) De fit-functie hiervoor is alvast gegeven.
We kiezen hier voor een andere fitfunctie als bij het vorige werkblad. De formule die we hier gebruiken is een vereenvoudigde versie van de formule van Van der Waals.
Maak daarom weer gebruik van van de extra optie `p0=` in de argumenten van de functie `curve_fit`.
```

```{tip}
:class: dropdown
Het zelfstandig afschatten van `p0` is lastig, maar omdat de relatie tussen $p$ en $V$ bekend is, kunnen we wel een eerste stap maken door twee van onze metingen te nemen ($p_0$ en $p_1$ en $V_0$ en $V_1$), delen we die waarden door elkaar en nemen we links en rechts de logaritme krijgen we:

$$
  log(\frac{p_0}{p_1})=log(\frac{V_0}{V_1})(-n)
$$

Zo hebben we een schatting ($n_{init}$) voor $n$ gevonden. Door die waarde nu te substitueren vinden we een initiele guess ($a_{init}$) voor de waarde van $a$:

$$
  a = p_0V_0^{n_{init}}
$$

Let op het - teken!
Waar we nog verder rekening mee moeten houden is dat een verkeerde waarde voor $n_{init}$ kan zorgen voor hele grote fouten in $a_{init}$ omdat die exponentieel mee telt.
Omdat $p$ en $V$ fluctueren door het gering aantal deeltjes kunnen we beter waarden voor sampelen waarbij we een keuze maken moeten tussen grotere sample size voor reduceren van ruis en kleine sampele size om het effect van de zuiger klein te houden:

    p0 = np.mean(pressures[100:110])
    p1 = np.mean(pressures[N:N+10])
    V0 = np.mean(volumes[100:110])
    V1 = np.mean(volumes[N:N+10])

    n_init = -np.log(p0/p1) / np.log(V0/V1)
    a_init = p0 * V0**(-n_init)

```


```python tags=["NB6_8"]
p0 = np.mean(pressures[100:110])
p1 = np.mean(pressures[-10:])
V0 = np.mean(volumes[100:110])
V1 = np.mean(volumes[-10:])

n_init = -np.log(p0/p1) / np.log(V0/V1)
a_init = p0 * V0**(n_init)
print(n_init)
print(a_init)
```

```python tags=["NB6_9"]
def power_law(vol, a, b, n):
    return a * (vol-b)**n    

start = 100                       # eerste stappen weg: druk is dan nog aan het opbouwen
popt, pcov = curve_fit(power_law, volumes[start:], pressures[start:], p0=[a_init, 0, -n_init])
a_fit, b_fit, n_fit = popt
print(f"n = {n_fit:.2f} ± {np.sqrt(pcov[2,2]):.2f}   (isotherm verwacht: -1)")
print(f"b = {b_fit:.1f} nm^2   (oppervlak deeltjes N*pi*R^2 = {N*np.pi*RADIUS**2:.1f} nm^2)")

plt.figure()
plt.plot(volumes, pressures, '.', ms=2, label='simulatie')
plt.plot(volumes[start:], power_law(volumes[start:], *popt), 'k-', label=f'fit, n = {n_fit:.2f}')
plt.xlabel('Volume [nm$^2$]')
plt.ylabel('Pressure [a.u.]')
plt.legend()
plt.show()

```

Als alles klopt, zie je dat de exponent van dit $(P,V)$-diagram heel dicht in de buurt zit van het gedrag dat je verwacht. Als je goed kijkt zie je dat de temperatuur voor kleinere volumes een steeds grotere afwijking vertoont. 

```{exercise} falende thermostaat
:label: ex-thermostat-06
Als je ervan uit kan gaan dat de afvoer van warmte evenredig is met het verschil tussen de starttemperatuur en de actuele temperatuur, verklaar dan waarom de temperatuur toeneemt voor kleine volumes.
```

```{solution} ex-thermostat-06
De zuiger doet steeds sneller arbeid op het gas: $P_W = p \cdot \frac{dV}{dt}$ met $p \propto 1/V$ en $\frac{dV}{dt}$ constant, dus bij een klein volume komt er per seconde veel meer energie bij. De thermostaat moet die energie als warmte weer afvoeren. De afvoer is evenredig met $T_\text{gas} - T_\text{wand}$, en het gas botst niet vaker tegen de boven- en onderwand: dat aantal hangt af van $N$, $v$ en de hoogte, en die blijven gelijk. Meer warmte afvoeren kan dus alleen als het temperatuurverschil groter wordt. Daarom loopt $T$ op bij kleine volumes, en daardoor is de fit-exponent ook iets groter dan 1 ($n \approx -1{,}3$).
```


Al met al lijkt het resultaat van de simulatie er redelijk uit te zien.
Maar om een sterkere indicatie te hebben dat de simulatie correct is, moeten we weer een goede test verzinnen om de simulatie te verifiëren.
In dit geval kunnen we opnieuw controleren of de simulatie voldoet aan de eerste hoofdwet.

```{exercise} eerste hoofdwet herhaald
:label: ex-thermostat-07
De interne energie, de arbeid en de warmte (mits met de juiste voorfactoren en de juiste tekens) vormen een contstante som volgens formule 2.37 van het boek. Maak een grafiek die deze som plot als functie van het volume en laat zien dat deze inderdaad vlak is. Let hierbij vooral goed op je eenheden. Deze zijn namelijk gekozen bij het bepalen van de constanten aan het begin van dit werkblad. 
Om het jezelf makkelijker te maken kun je de verschillende grootheden onafhankelijk van elkaar plotten en de resultaten controleren, voordat je de definitieve grafiek opstelt.  
```

```python tags=["NB6_10"]
plt.figure()
plt.xlabel('Volume [nm$^{2}$]')
plt.ylabel('Energy [J]')

# maak de juiste combinatie van `temperatures`, `works`, en `heats` die contstant is. Let daarbij netjes op de eenheden. 
# plot deze combinatie als functie van de `volumes`.

# eerste hoofdwet: dU = Q - W (W = arbeid door het gas), dus U + W - Q = constant
U = N * k_B * temperatures          # J, 2D: f=2, U = N kT
W = works * E_UNIT                  # J
Q = heats * E_UNIT                  # J
som = U + W - Q

plt.plot(volumes, U - U[0], label='$U - U_0$')
plt.plot(volumes, W, label='$W$ (door gas)')
plt.plot(volumes, Q, label='$Q$ (naar gas)')
plt.plot(volumes, som - som[0], 'k', lw=2, label='$U + W - Q$')
plt.legend()
plt.show()

print(f"W = {W[-1]:.2e} J, Q = {Q[-1]:.2e} J, verandering som = {som[-1] - som[0]:.1e} J")
```

In het boek wordt uitgelegd dat er maar twee vormen van energieoverdracht zijn van een systeem naar de omgeving. Dit kan via warmteoverdracht of via arbeid.
Bijzonder is dat deze beide grootheden alleen de snelheid van de moleculen beïnvloeden.
Toch zullen we in het volgende werkblad zien dat er een fundamenteel verschil zit in de werking van deze twee macroscopische grootheden. 

```{exercise}
Klaar? Bekijk de twee versies, kies de beste en doe een `Pull Request` naar `Main`. Je partner reviewt de code, doet eventueel suggesties. Je partner is ook degene die uiteindelijke  de Pull Request goed keurt.
```

```{exercise} 🌶 Uitbreiding
:label: ex-thermostat-08
In bovenstaande simulatie zijn de onder- en bovenwand allebei een thermostaat die naar dezelfde temperatuur toewerken.
Als we die temperaturen verschillend maken, kunnen we kijken naar de thermische geleiding van het gas. 

- Maak nu een nieuwe simulatie met een volume met dezelfde breedte maar vier keer de hoogte, waarin de zuiger stilstaat. 
- Hou de dichtheid van de deeltjes hetzelfde, dus breid het aantal deeltjes uit naar 160. 
- Zet de temperatuur van de bovenwand op 150% en die van de onderwand op 50% van de starttemperatuur. 
- Door het warmtecontact via de bovenwand en de onderwand apart te rekenen, kan je zien hoeveel warmte er door het volume heenstroomt.
- Controller of deze warmtestroom evenredig is met het temperatuurverschil en omgekeerd evenredig met de afstand. (nogmaals: hou de dichtheid van de deeltjes constant)
- Geef de warmtegeleidingscoëfficiënt in W/K van het ideaalgas in je simulatie. (Opmerking: De warmtegeleidingscoëfficiënt wordt normaal gegeven in W/mK, maar in onze tweedimensionale simulatie valt de lengteafhankelijkheid er uit)
```

Aanpak: zuiger stil, bovenwand heet en onderwand koud. Een deeltje dat een wand raakt, wordt geschaald met $\sqrt{T_\text{wand}/T_\text{laag}}$. Hierbij is $T_\text{laag}$ de temperatuur van het kwart van de deeltjes dat het dichtst bij die wand zit. Met de gemiddelde temperatuur van álle deeltjes zou de hete wand een deeltje dat al heet is nóg heter maken. Na een inlooptijd meten we de warmte die boven het gas in gaat en onder het gas uit gaat. Om het sneller te maken worden de botsingen in één keer met numpy gezocht.

```python tags=["NB6_11"]
def handle_collisions_snel(particles):
    """ zelfde als handle_collisions, maar overlap in één keer met numpy zoeken """
    r = np.array([p.r for p in particles])
    d2 = ((r[:, None, :] - r[None, :, :])**2).sum(axis=-1)
    for a, b in zip(*np.nonzero(np.triu(d2 < (2 * RADIUS)**2, 1))):
        particle_collision(particles[a], particles[b])

def wand_thermostaat(particle):
    """ boven: wand op T_boven, onder: wand op T_onder; warmte apart bijhouden """
    global heat_boven, heat_onder
    if particle.r[1] > box_height/2 - particle.R:
        particle.r[1] = box_height/2 - particle.R
        kin_voor = particle.kin_energy
        particle.v[1] = -abs(particle.v[1])
        particle.v *= np.sqrt(T_boven / T_laag_boven)
        heat_boven += particle.kin_energy - kin_voor
    elif particle.r[1] < -box_height/2 + particle.R:
        particle.r[1] = -box_height/2 + particle.R
        kin_voor = particle.kin_energy
        particle.v[1] = abs(particle.v[1])
        particle.v *= np.sqrt(T_onder / T_laag_onder)
        heat_onder += particle.kin_energy - kin_voor

def geleiding(hoogte, dT, inloop=5000, meten=20000):
    """ hoogte in eenheden BOX_SIZE_0, dT als fractie van T0. Geeft warmtestroom (W), T_wand verschil (K), profiel """
    global N, box_length, box_height, v_piston, work, impulse_outward
    global T_boven, T_onder, T_laag_boven, T_laag_onder, heat_boven, heat_onder
    N = 40 * hoogte                               # zelfde dichtheid
    box_length, box_height = BOX_SIZE_0, hoogte * BOX_SIZE_0
    v_piston, work, impulse_outward = 0.0, 0.0, 0.0
    deeltjes = []
    create_particles(deeltjes)
    T0 = temperature(deeltjes)
    T_boven, T_onder = (1 + dT) * T0, (1 - dT) * T0
    heat_boven = heat_onder = 0.0
    bins = np.linspace(-box_height/2, box_height/2, 9)
    ek_som, aantal = np.zeros(8), np.zeros(8)
    for i in range(inloop + meten):
        if i == inloop:
            heat_boven = heat_onder = 0.0
        for p in deeltjes:
            p.update_position()
        handle_collisions_snel(deeltjes)
        y = np.array([p.r[1] for p in deeltjes])
        ek = np.array([p.kin_energy for p in deeltjes])
        T_laag_boven = ek[y > box_height/4].mean() * E_UNIT / k_B
        T_laag_onder = ek[y < -box_height/4].mean() * E_UNIT / k_B
        for p in deeltjes:
            left_right_collision(p)
            wand_thermostaat(p)
        if i >= inloop:
            idx = np.clip(np.digitize(y, bins) - 1, 0, 7)
            ek_som += np.bincount(idx, ek, 8)
            aantal += np.bincount(idx, minlength=8)
    tijd = meten * DT * 1e-12                                   # s
    P_warmte = (heat_boven - heat_onder) / 2 * E_UNIT / tijd    # gemiddelde van in en uit, W
    profiel = (bins[:-1] + bins[1:]) / 2, ek_som / aantal * E_UNIT / k_B
    print(f"h = {box_height:.0f} nm, N = {N}, dT = {T_boven - T_onder:.0f} K: "
          f"in {heat_boven*E_UNIT/tijd:.2e} W, uit {-heat_onder*E_UNIT/tijd:.2e} W")
    return P_warmte, T_boven - T_onder, profiel

N_oud = N
P_a, dT_a, prof_a = geleiding(4, 0.5)       # opdracht: 4x hoogte, 150% / 50%
P_b, dT_b, prof_b = geleiding(4, 0.25)      # half zo groot temperatuurverschil
P_c, dT_c, prof_c = geleiding(2, 0.5)       # half zo hoog (en half zo veel deeltjes)
N = N_oud

# wet van Fourier in 2D: P = kappa * b * dT/dy  (b = breedte). Helling uit het midden van het gas (niet de bins tegen de wand)
print()
for naam, P, prof in [('a: h=40, dT=50%', P_a, prof_a), ('b: h=40, dT=25%', P_b, prof_b), ('c: h=20, dT=50%', P_c, prof_c)]:
    helling = np.polyfit(prof[0][1:-1], prof[1][1:-1], 1)[0]          # K/nm
    print(f"{naam}: P = {P:.2e} W, dT/dy = {helling:5.2f} K/nm, "
          f"kappa = {P / (BOX_SIZE_0 * helling):.1e} W/K")

plt.figure()
plt.plot(prof_a[0], prof_a[1], 'o-', label='h = 40 nm, dT = 50%')
plt.plot(prof_b[0], prof_b[1], 's-', label='h = 40 nm, dT = 25%')
plt.plot(prof_c[0], prof_c[1], '^-', label='h = 20 nm, dT = 50%')
plt.xlabel('y [nm]')
plt.ylabel('Temperatuur [K]')
plt.legend()
plt.show()
```

```{solution} ex-thermostat-08
Resultaat (40 nm hoog, 160 deeltjes, wanden op 150% en 50% van $T_0 \approx 270$ K):

- In stationaire toestand gaat er boven evenveel warmte het gas in als er onder uit gaat (beide $\approx 5 \cdot 10^{-10}$ W), en het temperatuurprofiel is lineair. Dat is precies wat de wet van Fourier voorspelt.
- Half zo groot temperatuurverschil: de warmtestroom wordt ook half zo groot ($2{,}7$ vs $5{,}2 \cdot 10^{-10}$ W). Hij is dus evenredig met $\Delta T$.
- Half zo hoog (met dezelfde dichtheid): de warmtestroom wordt maar $\approx 1{,}3\times$ zo groot in plaats van $2\times$. Dat komt door een temperatuursprong bij de wanden: het gas vlak bij de wand bereikt de wandtemperatuur niet. Die sprong is bij beide hoogtes even groot en telt dus bij de lage doos relatief zwaarder. Kijk je naar de temperatuurgradiënt in het gas zelf ($P = \kappa \, b \, \frac{dT}{dy}$), dan geldt de evenredigheid wel.
- Warmtegeleidingscoëfficiënt uit de helling in het midden: $\kappa \approx 6$–$9 \cdot 10^{-12}$ W/K, voor alle drie de simulaties ongeveer gelijk. Het is dus een eigenschap van het gas.
```
