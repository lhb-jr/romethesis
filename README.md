# Forensic Textual Architecture of the New Testament

A forensic, source-critical taxonomy and literary dependency model mapping the compositional mechanics of the New Testament canon against contemporaneous Greco-Roman and Hellenistic-Jewish literature.


## Canonical Dependency Graph


```mermaid
graph TD
    EXT["<b>External Classical & Jewish Sources</b><br/>Josephus, Homer, Euripides, LXX, Philo,<br/>Seneca, Cicero/Demosthenes, Stoic Diatribe, Pliny/Menander"]

    MARK["<b>Gospel of Mark</b><br/><i>Narrative Archetype</i>"]
    MATT_LUKE["<b>Matthew & Luke-Acts</b><br/><i>Narrative & Apostolic Expansion</i>"]

    COR1["<b>1 Corinthians</b><br/><i>Root: Ecclesiology / Stoic Casuistry</i>"]
    THESS1["<b>1 Thessalonians</b><br/><i>Root: Parousia / Consolation</i>"]
    PHLM["<b>Philemon</b><br/><i>Root: Legal / Patronage</i>"]
    JOHN["<b>Gospel of John</b><br/><i>Theological Rewrite of Synoptics</i>"]

    GAL["<b>Galatians</b><br/><i>Polemical Spin-off</i>"]
    ROM["<b>Romans</b><br/><i>Systematic Treatise</i>"]
    COR2["<b>2 Corinthians</b><br/><i>Sequel / Apologia</i>"]
    THESS2["<b>2 Thessalonians</b><br/><i>Apocalyptic Correction</i>"]

    COL["<b>Colossians</b><br/><i>Cosmic Head + Philemon Cast</i>"]
    EPH["<b>Ephesians</b><br/><i>Liturgical Expansion</i>"]
    PAST["<b>Pastoral Epistles</b><br/><i>1 & 2 Timothy, Titus — Institutional Domestication</i>"]

    EXT --> MARK
    EXT --> COR1
    EXT --> THESS1
    EXT --> PHLM

    MARK --> MATT_LUKE
    MARK --> GAL
    MARK --> JOHN

    MATT_LUKE --> COR1
    MATT_LUKE --> THESS1
    MATT_LUKE --> JOHN

    COR1 --> GAL
    COR1 --> ROM
    COR1 --> COR2
    COR1 --> COL

    ROM --> GAL

    THESS1 --> THESS2
    THESS1 --> COL

    PHLM --> COL

    COL --> EPH
    EPH --> PAST
```
## Overview

Rather than treating early Christian texts as unmediated historical reportage or isolated oral traditions, this repository models the canon as a unified, multi-layered literary workshop. By cross-referencing internal narrative seams, lexical borrowings, and proper nouns against primary classical and first-century control texts (Flavius Josephus, the Septuagint, Homer, Euripides, Philo of Alexandria, Seneca, and Cicero), two core structural mechanisms emerge:

1. **Mark as the Generative Parent Node:** The Gospel of Mark functions as the primary narrative engine of the canon—lifting its Galilean-to-Jerusalem plot sequence from Josephus's *Vita* and Greco-Roman epic tropes, while constructing an allegorical stage set out of Semitic pun-toponyms and ironic character labels (*antiphrasis*).
2. **Epistolary Root Nodes & Spin-offs:** Rather than predating the Gospel narratives, the epistolary corpus radiates outward from distinct foundational prototypes (**1 Corinthians**, **1 Thessalonians**, and **Philemon**) that draw directly on Greco-Roman philosophical/rhetorical genres and the Luke-Acts narrative world before cross-pollinating into later polemical and institutional texts (**Galatians**, **Romans**, **2 Corinthians**, **Colossians/Ephesians**, and the **Pastorals**).

---

## Canonical Dependency Graph

```mermaid
graph TD
    EXT["<b>External Classical & Jewish Control Corpus</b><br/>Josephus, Homer, Euripides, LXX, Philo,<br/>Seneca, Cicero/Demosthenes, Stoic Diatribe, Pliny/Menander"]

    EXT --> MARK["<b>Gospel of Mark</b><br/><i>Generative Narrative Parent Node</i>"]
    EXT --> MATT_LUKE
    EXT --> COR1
    EXT --> THESS1
    EXT --> PHLM

    MARK --> MATT_LUKE["<b>Matthew & Luke-Acts</b><br/><i>Narrative & Apostolic Expansion</i>"]
    MARK --> JOHN["<b>Gospel of John</b><br/><i>Philosophical Rewrite</i>"]
    MARK --> GAL

    MATT_LUKE --> JOHN
    MATT_LUKE --> COR1["<b>1 Corinthians</b><br/><i>Root Node: Ecclesiology & Stoic Casuistry</i>"]
    MATT_LUKE --> THESS1["<b>1 Thessalonians</b><br/><i>Root Node: Consolation & Parousia</i>"]

    PHLM["<b>Philemon</b><br/><i>Root Node: Legal & Patronage</i>"] --> COL

    COR1 --> GAL["<b>Galatians</b><br/><i>Polemical Spin-off</i>"]
    COR1 --> ROM["<b>Romans</b><br/><i>Systematic Treatise</i>"]
    COR1 --> COR2["<b>2 Corinthians</b><br/><i>Sequel & Apologia</i>"]
    COR1 --> COL

    THESS1 --> THESS2["<b>2 Thessalonians</b><br/><i>Apocalyptic Correction</i>"]
    THESS1 --> COR1

    ROM --> GAL
    ROM --> COL["<b>Colossians</b><br/><i>Cosmic Head + Philemon Cast</i>"]
    GAL --> COL

    COL --> EPH["<b>Ephesians</b><br/><i>Liturgical Expansion</i>"]
    EPH --> PAST["<b>Pastoral Epistles</b><br/><i>1 & 2 Timothy, Titus</i>"]
```

---

## Markan Onomastic Taxonomy (69 Proper Nouns)

An exhaustive forensic classification of all personal names and toponyms in the Gospel of Mark demonstrates a four-tier compositional strategy: outer layers of scriptural typology, Josephan regional geography, and high-frequency demographic filler establish surface *verisimilitude*, while virtually every uncorroborated Aramaic epithet and landmark functions as deliberate paronomasia (*wordplay*) or *antiphrasis* (ironic naming).

| Taxonomic Category | Attestation & Literary Function | Complete Markan Dataset (69 Proper Nouns) |
| :--- | :--- | :--- |
| **I. Septuagintal & Mythic Typology (12)** | Derived from Hebrew Scripture/LXX; establishes prophetic continuity and sacred space. | Abraham, Isaac, Jacob, Moses, Elijah, Isaiah, David, Abiathar, Israel, Jordan, Sodom, Gomorrah |
| **II. Josephan Political & Regional Geography (20)** | Attested in Josephus and Greco-Roman administration; supplies the macro-geographical and political scaffolding (*verisimilitude*). | Herod (Antipas), Herodias, Philip (Tetrarch), Pontius Pilate, John (the Baptist), Galilee, Judea, Jerusalem, Capernaum, Bethsaida, Gennesaret, Tyre, Sidon, Decapolis, Caesarea Philippi, Jericho, Idumea, Cyrene, Arimathea, Nazareth |
| **III. High-Frequency Onomastic & Classical Filler (22)** | Statistically dominant first-century Jewish and Greco-Roman names; populates the narrative with realistic background figures. | Jesus, Simon, James, John (son of Zebedee), Judas, Joseph/Joses, Mary, Salome, Levi, Alphaeus, Zebedee, Matthew, Thomas, Thaddaeus, Andrew, Philip (Apostle), Bartholomew, Alexander, Rufus, Caesar, Mount of Olives *(plus secondary homonyms)* |
| **IV. Uncorroborated Semitic & Greco-Latin Paronomasia (15)** | Absent from Josephus and contemporary Judean inscriptions; functions as allegorical staging, *antiphrasis*, or satirical characterization. | Peter (*Petros*), Boanerges, Iscariot, Cananaean, Legion, Gerasenes, Jairus, Dalmanutha, Bartimaeus/Timaeus, Bethphage, Bethany, Gethsemane, Barabbas, Golgotha, Magdalene |

### Diagnostic Paronomasia (Category IV Key)

* **Constructed Toponyms:**
  * **Bethphage** (*Beit Pagi* — "House of Unripe Figs", Mk 11:1): Unattested village staged immediately prior to the cursing of the barren fig tree (Mk 11:12–14).
  * **Bethany** (*Beit Anya* — "House of Affliction/Poverty", Mk 11:1, 14:3): Unattested settlement housing **Simon the Leper**.
  * **Gethsemane** (*Gat Shemanim* — "Oil Press", Mk 14:32): Unattested garden where the *Mashiach* ("Anointed/Oiled One") undergoes crushing agony prior to arrest.
  * **Golgotha** (*Gulgulta* — "The Skull", Mk 15:22): Unattested execution landmark symbolizing death and Adamic burial typology.
  * **Gerasenes** (*garash* — "to cast out", Mk 5:1): Geographic impossibility thirty miles inland from the Sea of Galilee, selected as a lexical pun for the exorcism of **Legion** (*Legio X Fretensis*, boar emblem) into swine.
* **Ironic & Symbolic Epithets:**
  * **Peter** (*Petros* / *Kephas* — "The Rock", Mk 3:16): Unattested as a given name; sustained *antiphrasis* for the brittle disciple who sinks, sleeps, and denies Jesus three times, contrasted against **Mary Magdalene** (*Migdal* — "The Tower", Mk 15:40).
  * **Boanerges** ("Sons of Thunder", Mk 3:17): Pseudo-Aramaic label characterizing the volatile sons of Zebedee.
  * **Judas Iscariot** (*Ish-Sheqer* — "Judah, Man of Falsehood" / *sagar* — "handing over", Mk 3:19, 14:10): Personification of betrayal.
  * **Barabbas** (*Bar-Abba* — "Son of the Father", Mk 15:7): Invented courtroom double in an uncorroborated Passover release drama.
  * **Jairus** (*Yair* — "He Awakens", Mk 5:22): Synagogue official whose deceased daughter is awakened.
  * **Bartimaeus** (*Bar-Timaios* — "Son of Honor/Unclean", Mk 10:46): Sole named healing recipient, gaining sight while the disciples remain spiritually blind.

