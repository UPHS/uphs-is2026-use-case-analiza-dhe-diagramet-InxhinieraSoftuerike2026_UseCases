# Java 08: Modelimi Struktural i Sistemit


## 1. Identifikimi i Klasave (Noun Extraction)
Bazuar në Use Case-in e javëve të kaluara, listoni emrat (nouns) që janë identifikuar si klasa potenciale dhe bëni një përshkrim të shkurtër.

| Emri i Klasës | Përshkrimi i shkurtër | Tipi (Entity/Control/Boundary) |
| :--- | :--- | :--- |
| Psh. Libri | Përfaqëson materialin fizik që huazohet. | Entity |
| Psh. Studenti | Përdoruesi që kryen huazimin. | Entity |
| Psh. MenaxheriHuazimit | Kontrollon logjikën e procesit të huazimit. | Control |

---

## 2. Diagrami i Klasave (UML Class Diagram)
Ju lutem vendosni këtu diagramin tuaj. Mund të përdorni një foto (nga StarUML, Draw.io) ose kodin **Mermaid**.

### [Opsioni A: Foto]
![Diagrami i Klasave](vendi_ku_eshte_foto_juaj.png)

### [Opsioni B: Mermaid.js file]
```mermaid
classDiagram
    class Studenti {
        +String ID
        +String emri
        +huazoLibër()
    }
    class Libri {
        +String ISBN
        +String titulli
        +isAvailable()
    }
    Studenti "1" --> "0..*" Libri : huazon
