# MARBALLS - Game Design Document

> **Versione**: 1.0
> **Data**: Gennaio 2026
> **Piattaforma**: Mobile (iOS/Android)
> **Engine**: Unity

---

## 1. OVERVIEW

### 1.1 Concept

**Marballs** è un gioco mobile di biglie con piste esagerate che includono salti, giri della morte, e elementi spettacolari. Il giocatore lancia la biglia con uno swipe verticale e la guida attraverso percorsi folli usando tilt, power-up e spin aerei.

### 1.2 Pillars di Design

| Pillar | Descrizione |
|--------|-------------|
| **Spettacolarità** | Piste "wow" che generano momenti virali |
| **Accessibilità** | Input intuitivo, zero curva di apprendimento |
| **Profondità** | Sistemi stratificati per giocatori esperti |
| **Condivisibilità** | Replay e ghost racing per engagement social |

### 1.3 Direzione di Design

**Singleplayer Social** - Ghost racing, replay sharing, sfide asincrone.

Motivazioni:
- Massimizza il potenziale virale delle piste spettacolari
- La fisica variabile diventa feature (momenti unici) invece di bug
- Zero matchmaking = perfetto per casual mobile
- Fattibile per team indie (no server dedicati real-time)

### 1.4 Target Audience

- **Primario**: Casual mobile gamers (18-35 anni)
- **Secondario**: Speedrunner e completisti
- **Terziario**: Content creator (TikTok, Reels)

---

## 2. CORE GAMEPLAY

### 2.1 Game Loop

```
┌─────────────────┐
│  Scegli Pista   │
└────────┬────────┘
         │
         v
┌─────────────────┐
│ Scegli Materiale│
└────────┬────────┘
         │
         v
┌─────────────────┐
│ Scegli Power-Up │
└────────┬────────┘
         │
         v
┌────────────────────────────────────────────────┐
│              GAMEPLAY LOOP                      │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐  │
│  │  Swipe   │───>│  Corsa   │───>│ Risultato│  │
│  │ (Lancio) │    │(Tilt+IP) │    │ (Tempo)  │  │
│  └──────────┘    └──────────┘    └──────────┘  │
└────────────────────────┬───────────────────────┘
                         │
           ┌─────────────┼─────────────┐
           v             v             v
    ┌───────────┐ ┌───────────┐ ┌───────────┐
    │  Riprova  │ │ Condividi │ │  Sfida    │
    │           │ │  Replay   │ │  Amico    │
    └───────────┘ └───────────┘ └───────────┘
```

### 2.2 Meccanica di Lancio

**Input**: Swipe verticale dal basso verso l'alto

| Parametro | Effetto |
|-----------|---------|
| Velocità swipe | Determina potenza (range: 3-15 unità di forza) |
| Angolo swipe | Swipe angolato impartisce spin laterale iniziale |

**Feedback Lancio**:
- **Anticipazione**: Elemento visivo che si carica (fionda/catapulta)
- **Impatto**: Screen shake leggero, burst particellare
- **Follow-through**: Camera che segue la biglia fluidamente

### 2.3 Controllo Post-Lancio

**Input**: Tilt del device per micro-correzioni

| Aspetto | Specifica |
|---------|-----------|
| Sensibilità | Regolabile nelle opzioni |
| Effetto | Micro-correzioni laterali |
| Intensità | Leggero, non domina il gameplay |

### 2.4 Parametri Fisica Base

```yaml
Physics:
  massa_range: 1.0 - 3.0
  attrito_ghiaccio: 0.1
  attrito_legno: 0.5
  attrito_sabbia: 0.8
  rimbalzo_range: 0.3 - 0.7
  drag: minimo (sensazione di velocità)

Feel_Target: "Weighty but responsive"
```

### 2.5 Session Design

| Metrica | Target |
|---------|--------|
| Run singola | 30-60 secondi |
| Sessione media | 5-10 minuti (5-15 run) |
| Checkpoint | Ogni 15-20 secondi |

---

## 3. SISTEMA MATERIALI

### 3.1 Filosofia

Il sistema materiali aggiunge **strategia pre-corsa** senza complicare l'esecuzione. Il giocatore sceglie il materiale PRIMA di lanciare, basandosi sull'anteprima della pista.

### 3.2 Materiali e Proprietà

| Materiale | Velocità | Controllo | Rimbalzo | Peso | Resistenza | Punto di Forza |
|-----------|----------|-----------|----------|------|------------|----------------|
| **Vetro** | +++ | - | ++ | Leggero | -- | Discese dritte, velocità pura |
| **Acciaio** | + | ++ | - | Pesante | +++ | Curve strette, resistenza vento |
| **Legno** | ++ | ++ | + | Medio | + | Piste miste, galleggia su acqua |
| **Gomma** | - | +++ | +++ | Medio | + | Rampe, salti, precision landing |
| **Marmo** | ++ | + | -- | Pesante | ++ | Momentum su superfici lisce |

### 3.3 Comportamenti Specifici

**Vetro**
- Accelera rapidamente, raggiunge velocità massima alta
- Difficile da controllare con tilt (risposta nervosa)
- Rimbalza bene ma si "frantuma" (penalità tempo) dopo 3 impatti forti
- Ideale per: speedrun su piste dritte, giocatori esperti

**Acciaio**
- Lento ad accelerare ma mantiene momentum
- Risposta tilt stabile e prevedibile
- Ignora il 50% della forza del vento
- Assorbe impatti senza rimbalzare (si ferma)
- Ideale per: piste ventose, curve tecniche

**Legno**
- Bilanciato su tutti i parametri
- GALLEGGIA su sezioni acqua (altri affondano/rallentano)
- Grip aumentato su superfici naturali (erba, terra)
- Ideale per: piste miste, nuovi giocatori, sezioni acquatiche

**Gomma**
- Lento su superfici lisce
- GRIP MASSIMO: tilt ha effetto doppio
- Rimbalzo controllato (mantiene direzione dopo impatto)
- Ideale per: piste con molti salti, precision platforming

**Marmo**
- Alto momentum: difficile da fermare una volta in movimento
- Scivola perfettamente su superfici lisce (bonus velocità)
- Quasi zero rimbalzo (si ferma agli impatti)
- Ideale per: piste lucide/ghiacciate, linee pulite

### 3.4 Bilanciamento Rock-Paper-Scissors

Nessun materiale è "il migliore" - dipende dalla pista:

| Pista Esempio | Materiale Ottimo | Materiale Scarso |
|---------------|------------------|------------------|
| Vulcano Express (discese ripide) | Vetro | Acciaio |
| Labirinto Ventoso (curve, vento) | Acciaio | Vetro |
| Cascate Tropicali (acqua, salti) | Legno | Marmo |
| Glacier Run (ghiaccio) | Marmo | Gomma |

### 3.5 Sinergie Materiale-Superficie

| Superficie | Materiale Favorito | Materiale Svantaggiato |
|------------|-------------------|------------------------|
| Ghiaccio | Marmo (+velocità) | Gomma (troppo grip) |
| Acqua | Legno (galleggia) | Marmo, Acciaio (affondano) |
| Vento | Acciaio (resiste) | Vetro (vola via) |
| Rampe/Salti | Gomma (rimbalzo controllato) | Marmo (zero rimbalzo) |
| Curve strette | Acciaio, Gomma | Vetro, Marmo |

### 3.6 Progressione Sblocco

```
Livello 1-5:   Solo VETRO (tutorial)
Livello 6:    Sblocca LEGNO
Livello 12:   Sblocca GOMMA
Livello 18:   Sblocca ACCIAIO
Livello 25:   Sblocca MARMO
```

**Sblocco alternativo**: Completare sfide specifiche con stella d'oro.

---

## 4. SISTEMA POWER-UP

### 4.1 Filosofia

Sistema **ibrido**: un power-up scelto prima della corsa (strategia) + pickup minori durante la corsa (esplorazione linee).

### 4.2 Power-Up Pre-Selezionati

Il giocatore sceglie **1 power-up** prima di iniziare.
Attivazione: **tap su icona** o **doppio tap ovunque**.

#### Categoria MOVIMENTO

| Power-Up | Effetto | Durata | Usi | Skill Expression |
|----------|---------|--------|-----|------------------|
| **Turbo Boost** | +50% velocità | 2 sec | 1 | Timing: usare in discesa |
| **Freno d'Emergenza** | Rallenta 80% | 1 sec | 2 | Salva da cadute |
| **Salto** | Biglia salta | Istantaneo | 2 | Shortcut aeree |

#### Categoria FISICA

| Power-Up | Effetto | Durata | Usi | Skill Expression |
|----------|---------|--------|-----|------------------|
| **Piuma** | -50% peso | 3 sec | 1 | Salti più lunghi |
| **Super Grip** | +100% aderenza | 3 sec | 1 | Curve impossibili |
| **Magnetismo** | Attrazione alla pista | 4 sec | 1 | Anti-caduta |

#### Categoria PROTEZIONE

| Power-Up | Effetto | Durata | Usi | Skill Expression |
|----------|---------|--------|-----|------------------|
| **Scudo** | Ignora 1 impatto | Fino a uso | 1 | Conservare per momento critico |
| **Stabilizzatore** | Ignora vento/scosse | 4 sec | 1 | Sezioni caotiche |
| **Anti-Caduta** | Respawn istantaneo | 1 salvataggio | 1 | Permette rischi |

### 4.3 Pickup Durante Corsa

Raccolti toccando la biglia mentre passa. Effetti immediati e minori.

| Pickup | Effetto |
|--------|---------|
| Boost Piccolo | +20% velocità per 1 sec |
| Moneta Tempo | -0.5 sec dal tempo finale |
| Stella Punteggio | +100 punti |
| Ricarica | Resetta cooldown power-up |

**Posizionamento**: Sempre su linee ALTERNATIVE, mai sulla linea ottimale.

### 4.4 Bilanciamento

Ogni power-up ha un **costo nascosto**:

| Power-Up | Vantaggio | Costo Nascosto |
|----------|-----------|----------------|
| Turbo Boost | Velocità | Perde controllo |
| Salto | Shortcut | Se sbaglia, perde tempo |
| Magnetismo | Sicurezza | Velocità limitata |
| Anti-Caduta | Permette rischi | Inutile se non cadi |

### 4.5 Sinergie Power-Up + Materiale

| Combinazione | Sinergia |
|--------------|----------|
| Vetro + Freno | Compensa scarsa controllabilità |
| Acciaio + Turbo | Compensa lenta accelerazione |
| Gomma + Salto | Massimizza controllo aereo |
| Marmo + Super Grip | Permette curve impossibili |

---

## 5. INTERACTION POINTS (IP)

### 5.1 Filosofia

```
REGOLA D'ORO:
Mancare un IP = perdi solo il BONUS
MAI = game over, rallentamento, o penalità
```

Il giocatore può IGNORARE tutti gli IP e completare la pista normalmente.

### 5.2 Tipi di Interaction Points

#### TAP SINGOLO (Facile)

```
Trigger:  Biglia passa vicino a elemento interattivo
Azione:   Tap sull'ELEMENTO (non sulla biglia)
Finestra: 1.5 - 2 secondi (generosa)
Feedback: Elemento si illumina + suono "ding"
```

**Esempi**:
- Tap su LEVA: apre shortcut per 3 secondi
- Tap su BOOSTER: +30% velocità per 1 sec
- Tap su MONETA GRANDE: +200 punti bonus
- Tap su TRAMPOLINO: biglia rimbalza più alto

**Visual Design**: Elemento lampeggia GIALLO quando la biglia si avvicina. Diventa VERDE nella finestra di attivazione.

#### SWIPE DIREZIONALE (Medio)

```
Trigger:  Biglia in aria dopo rampa/salto
Azione:   Swipe nella direzione desiderata
Finestra: 0.8 - 1.5 secondi
Feedback: Frecce direzionali attorno alla biglia
```

**Esempi**:
- Swipe SINISTRA/DESTRA: sterza in aria
- Swipe SU: estende il salto
- Swipe GIÙ: picchiata veloce

**Fallimento**: Biglia segue traiettoria fisica naturale. Nessuna penalità.

#### HOLD (Avanzato)

```
Trigger:  Sezione speciale "zona magnetica"
Azione:   Tenere premuto sul punto indicato
Finestra: 2-5 secondi (durata sezione)
Feedback: Cerchio che si riempie + vibrazione
```

**Esempi**:
- Hold su MAGNETE: biglia segue parete verticale
- Hold su TUNNEL: attraversa scorciatoia segreta
- Hold su BOOST ZONE: accelerazione continua

### 5.3 Mitigazioni Rischi

| Rischio | Mitigazione |
|---------|-------------|
| Distrazione dalla biglia | IP ai margini schermo, feedback audio anticipato |
| Imprecisione touch | Hitbox 1.5x dimensione visiva, finestre larghe |
| Sovraccarico cognitivo | Max 3-4 IP per corsa, introduzione graduale |
| Replay inquinati | Icone mostrano IP attivati (meta-game) |

### 5.4 Progressione IP

```
Livelli 1-10:   NESSUN IP (impara fondamentali)
Livelli 11-15:  Introduzione TAP (1-2 per pista)
Livelli 16-22:  TAP standard + introduzione SWIPE
Livelli 23-30:  Tutti i tipi, 3-4 per pista
Livelli 31+:    IP complessi, combinazioni
```

---

## 6. AIR SPIN SYSTEM

### 6.1 Concept

Quando la biglia è in aria e il giocatore fa uno swipe, viene applicata una **rotazione/spin** che influenza il comportamento all'atterraggio.

### 6.2 Tipi di Spin

| Input | Tipo | Effetto all'Atterraggio |
|-------|------|------------------------|
| Swipe ↑ | **Topspin** | Accelera dopo il rimbalzo, traiettoria bassa e lunga |
| Swipe ↓ | **Backspin** | Frena o rimbalza indietro, traiettoria alta |
| Swipe ← | **Sidespin Sx** | Curva a sinistra |
| Swipe → | **Sidespin Dx** | Curva a destra |
| Diagonali | **Combo** | Combinazione effetti (es: ↗ = accelera + curva dx) |

### 6.3 Parametri Spin

```yaml
Air_Spin_System:

  Input:
    soglia_minima_distanza: 50px
    soglia_minima_velocita: 200px/s
    zona_morta_centrale: 30px

  Intensita:
    minima: 0.3
    massima: 1.5
    formula: "base × swipe_speed_mult × material_mult"

  Timing:
    finestra_valida: "tutto il tempo in aria"
    bonus_apice: 1.2 (20% boost se swipe entro 0.3s dall'apice)
```

### 6.4 Feedback Visivo

**Durante il Volo**:
- Traccia swipe colorata (immediato)
- Anello di rotazione attorno alla biglia (persistente)
- Particelle direzionali (scia)

**Colori**:
- Topspin: Arancione/Rosso (caldo = velocità)
- Backspin: Blu/Ciano (freddo = freno)
- Sidespin: Verde/Viola (direzione)

**All'Impatto**:
- Scintille direzionali
- Suono specifico per tipo
- Effetto visivo traiettoria

### 6.5 Integrazione con Materiali

| Materiale | Topspin | Backspin | Sidespin | Special |
|-----------|---------|----------|----------|---------|
| **Vetro** | 1.3x boost | Rimbalzi multipli | Curva ampia | Rischio rottura |
| **Acciaio** | Standard | Frenata controllata | Curva precisa | Mantiene spin |
| **Gomma** | +50% grip | Stop quasi immediato | Curva stretta | Assorbe su lisce |
| **Legno** | Perde gradualmente | Imprevedibile ±15% | Curva organica | Suono distintivo |
| **Marmo** | Spin ridotto 0.7x | Spin ridotto 0.7x | Minima curva | Immune a spin nemici |

### 6.6 Priorità Input

```
1. Power-up attivo che richiede swipe → Azione power-up
2. IP SWIPE in zona attivo → Azione IP
3. Nessun contesto speciale → SPIN
```

### 6.7 Skill Expression

| Livello | Utilizzo Spin |
|---------|---------------|
| Principiante | Ignora, completa senza |
| Intermedio | Topspin/Backspin base |
| Avanzato | Spin diagonali intenzionali |
| Esperto | Combo spin + materiale, timing all'apice |

### 6.8 Bilanciamento

| Meccanismo | Effetto |
|------------|---------|
| Cap massimo 1.5x | Previene curve 180°, accelerazioni infinite |
| Superfici anti-spin | Sabbia assorbe 70%, Ghiaccio imprevedibile |
| Cooldown efficacia | 3s per recovery completo dopo spin multipli |

**Gap di potere**: ~25-30% vantaggio. Lo spin aiuta, non domina.

---

## 7. PISTE E AMBIENTI

### 7.1 Ambienti Tematici

| Tema | Caratteristiche | Difficoltà |
|------|-----------------|------------|
| **Tutorial/Legno** | Rampe semplici, insegna meccaniche | Facile |
| **Spazio** | Bassa gravità, piattaforme fluttuanti | Media |
| **Vulcano** | Lava (morte istantanea), geyser | Difficile |
| **Ghiaccio** | Superfici scivolose, stalattiti | Media-Difficile |
| **Fabbrica** | Ingranaggi rotanti, nastri trasportatori | Difficile |
| **Candy Land** | Superfici appiccicose, gelatina | Media |
| **Cyberpunk** | Laser, portali, gravità invertita | Nightmare |

### 7.2 Elementi Pista

**Statici**:
- Rampe e salti (vari angoli e distanze)
- Loop/giri della morte (richiedono velocità minima)
- Curve paraboliche (banking per velocità)
- Biforcazioni (scelta rischio/ricompensa)
- Tunnel (nascondono percorso, creano tensione)
- Ponti stretti (precisione richiesta)
- Scorciatoie segrete (reward per speedrunner)

**Dinamici**:
- Pendoli oscillanti
- Piattaforme mobili
- Barriere a tempo
- Zone vento (spinta laterale)
- Superfici rotanti
- Bumper (respingono)
- Trappole a tempo (spine retrattili)

**Hazard Fatali**:
- Caduta nel vuoto
- Lava/acqua/acido
- Schiacciamento
- Timeout (troppo lenti)

---

## 8. PROGRESSIONE E RETENTION

### 8.1 Progressione Lungo Termine

| Fase | Ore | Contenuto Sbloccato |
|------|-----|---------------------|
| Onboarding | 0-2 | Tutorial, 5 piste base, 3 biglie starter |
| Espansione | 2-10 | Piste normali, biglie rare, power-up base |
| Mastery | 10-30 | Piste difficili, biglie epiche, combo |
| Endgame | 30+ | Piste nightmare, biglie leggendarie, speedrun |

### 8.2 Sistemi Paralleli

- **Player Level**: XP generale, sblocca slot power-up e feature sociali
- **Biglia Level**: Uso ripetuto migliora stats (RPG-lite)
- **Pista Mastery**: 1-3 stelle, bonus per 100% completion
- **Season Rank**: Competitivo, reset periodico, reward esclusivi

### 8.3 Hook di Retention

**Daily**:
- Daily rewards con bonus streak
- Sfide giornaliere
- Pista del giorno con bonus monete

**Settimanale/Stagionale**:
- Reset classifiche settimanale
- Eventi stagionali con piste a tempo limitato
- Battle pass con tier gratuito generoso

**Social/Virale**:
- Replay automatico dei momenti migliori
- One-tap sharing su TikTok/Instagram
- Ghost racing contro amici
- Clan con obiettivi collettivi

### 8.4 Gestione Frustrazione

| Meccanismo | Effetto |
|------------|---------|
| Checkpoint generosi | Ogni 15-20 secondi |
| Pity system | Dopo N fallimenti, power-up gratuito |
| Revenge mode | Invincibilità temporanea dopo 3 morti |
| Skip opzionale | Guarda pubblicità per saltare sezione |

---

## 9. MONETIZZAZIONE

### 9.1 Valute

| Valuta | Acquisizione | Uso |
|--------|--------------|-----|
| **Monete** (soft) | Giocando | Biglie comuni, upgrade |
| **Gemme** (hard) | IAP, reward rare | Biglie premium |
| **Valuta evento** | Eventi limitati | Cosmetici esclusivi |

### 9.2 Modello (Etico)

- **Cosmetici premium** (no pay-to-win)
- **Battle pass** con tier free generoso
- **Rewarded video** opzionali per bonus
- **NO energy system** che blocca il gameplay

### 9.3 Leaderboard

- **Classifica Pure**: Nessun power-up, solo abilità
- **Classifica Equipped**: Power-up permessi

---

## 10. METRICHE DI SUCCESSO

### 10.1 Target per Pista

| Metrica | Target |
|---------|--------|
| Completion rate (normali) | 70-85% |
| Retry rate medio | 2-4 tentativi |

### 10.2 Target Retention

| Metrica | Target |
|---------|--------|
| D1 Retention | >40% |
| D7 Retention | >20% |
| D30 Retention | >10% |
| Session length | 5-10 minuti |

### 10.3 Target Sistemi

| Sistema | Metrica Target |
|---------|---------------|
| Materiali | Nessuno usato >40% overall |
| Power-Up | Nessuno usato >35% overall |
| IP | >60% giocatori attiva almeno 1 IP |
| Spin | >50% giocatori usa spin dopo tutorial |

---

## 11. PRIORITÀ SVILUPPO

### Fase 1: Core Loop
- [ ] Sistema lancio (swipe)
- [ ] Fisica biglia base
- [ ] Controllo tilt
- [ ] 3 materiali (Vetro, Legno, Gomma)
- [ ] 5 piste prototipo

### Fase 2: Profondità
- [ ] 4 power-up core
- [ ] Sistema pickup
- [ ] 2 materiali aggiuntivi
- [ ] 10 piste aggiuntive

### Fase 3: Interaction Points
- [ ] Sistema IP TAP
- [ ] Air Spin System
- [ ] Tutorial dedicati
- [ ] Feedback visivi/audio

### Fase 4: Social
- [ ] Ghost racing
- [ ] Replay system
- [ ] Sharing social
- [ ] Leaderboard

### Fase 5: Polish
- [ ] IP SWIPE e HOLD
- [ ] Eventi stagionali
- [ ] Battle pass
- [ ] Bilanciamento finale

---

## APPENDICE A: ESEMPIO PISTA

### "Cascate di Cristallo"

**Caratteristiche**:
- Superficie: 40% ghiaccio, 30% acqua, 30% normale
- Elementi: 2 cascate, 3 rampe, 1 sezione vento
- IP: 2 TAP (leve), 1 SWIPE (rampa centrale), 1 HOLD (tunnel)

**Strategie Possibili**:

| Approccio | Materiale | Power-Up | Strategia |
|-----------|-----------|----------|-----------|
| Speedrun | Marmo | Turbo | Ignora IP, linea diretta, boost su ghiaccio |
| Bilanciato | Legno | Salto | USA IP per shortcut, galleggia su acqua |
| Punteggio Max | Gomma | Moltiplicatore | Attiva TUTTI gli IP, raccoglie pickup |

---

## APPENDICE B: GLOSSARIO

| Termine | Definizione |
|---------|-------------|
| **IP** | Interaction Point - elemento interattivo opzionale |
| **Ghost** | Replay trasparente di un altro giocatore |
| **Spin** | Rotazione applicata in aria che influenza atterraggio |
| **Topspin** | Spin che accelera dopo l'atterraggio |
| **Backspin** | Spin che frena dopo l'atterraggio |
| **Sidespin** | Spin che curva lateralmente |
| **Pity System** | Aiuto automatico dopo fallimenti ripetuti |

---

*Documento generato con assistenza AI - Unity Game Designer Agent*
