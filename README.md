<div align="center">

<img src="assets/Expertify-cover-rounded.png" alt="Expertify cover" width="100%" />

# Expertify

**Six rule-based expert systems in CLIPS (facts, rules, file I/O and COOL objects), two of them driven from Java Swing GUIs through CLIPSJNI.**

<p>
  <img src="https://img.shields.io/badge/CLIPS-8E44AD?style=for-the-badge" alt="CLIPS" />
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Java_Swing-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java Swing" />
</p>

<a href="https://khaledashraf.vercel.app/en/projects/expertify"><b>Portfolio</b></a> &nbsp;•&nbsp; <a href="https://github.com/KhaledAshrafH/Expertify/issues"><b>Report an Issue</b></a>

</div>

---

## 📖 About

**Expertify** is a set of **six rule-based expert systems** written in **CLIPS** for the *Semantic Web* course at FCAI, Cairo University. Each system exercises a different part of the CLIPS language: ordered and template facts, pattern-matching rules with joins and tests, multifield matching, deffunctions with file I/O, fact queries, and the **COOL** object system with classes and message handlers.

Two of the systems also have **Java Swing front ends** that embed the CLIPS engine through **CLIPSJNI**. The Java code sends commands to a live CLIPS environment (`load`, `reset`, `eval`, `run`), so the GUI and the console use the same rule files.

## 🧠 The Expert Systems

| # | System | What it infers or computes | CLIPS features |
|:-:|---|---|---|
| 1 | **Family relations** | `parent`, `grandfather` and `grandmother` facts from `father` / `mother` facts | `deftemplate` + `deffacts`, `or` / `and` conditional elements, joins on shared variables |
| 2 | **Flag colours** 🖥️ | Every country whose flag contains a given colour (7 countries in the knowledge base) | multislot `Flag-Color`, `test` with `member$`, `deffacts` |
| 3 | **GPA calculator** 🖥️ | Reads `name g1 g2 g3 g4` records, writes each record with its average | `deffunction`, `open` / `read` / `printout` / `close`, `while` loop |
| 4 | **Shape objects** | `Shape` superclass, `Square` and `Rectangle` subclasses that compute their own area and perimeter | `defclass`, slot `allowed-values`, `defmessage-handler`, `send` |
| 5 | **Shape totals** | Sum of the areas and perimeters of all squares, rectangles and circles | `do-for-all-facts` fact-set queries, a rule with an empty LHS |
| 6 | **Person templates** | Parents with more than three children, and the parent(s) of a given child | multislot `STRING` slots, `length$`, `member$` |

🖥️ = has a Java Swing GUI

Problems 1 and 2 also have alternative solutions: `p1 Another Solution.clp` (ordered facts and `deffacts` instead of templates) and `p2 Another Solution.clp` (keyboard input through a `readColor` deffunction). `all.clp` combines all six problems in one file.

## ⚙️ How It Works

CLIPS is a **forward-chaining** production system. Facts go into working memory, the Rete network matches them against rule conditions, and each match becomes an activation on the agenda; `(run)` fires the activations. Two examples from the code:

```clips
; flag colours: one activation per (colour, country) pair where the colour is in the flag
(defrule printCountries
  (color ?c)
  (Countries (Country ?cName) (Flag-Color $?colors))
  (test (member$ ?c $?colors))
=>
  (printout t ?cName " have color " ?c crlf))

; family: a join through the shared variable ?b
(defrule grandmother
  (and (mother ?a ?b) (parent ?b ?c))
=>
  (assert (grandmother ?a ?c)))
```

The `grandmother` rule depends on `parent` facts that another rule derives, so it fires only after the `parent` rule has added them. That is chaining over derived facts.

The GUIs keep a CLIPS environment open through CLIPSJNI:

```mermaid
flowchart LR
  A["Swing window<br/>(CountriesFlagColors / CalcGPA)"] -- "load · reset · eval · run" --> B["CLIPSJNI<br/>net.sf.clipsrules.jni.Environment"]
  B --> C["CLIPS engine<br/>p2.clp / p3.clp"]
  C -- "printout t" --> D["Console"]
  C -- "output.txt" --> A
```

- **Flag colours**: **Run** asserts `(color <input>)` and runs the rules. The matching countries are printed to the console. The environment is then cleared and `p2.clp` reloaded, and every country added with **Assert Country** is asserted again, so user-added countries survive between queries.
- **GPA**: the user picks an input file and an output folder. The GUI calls `(calcGPA "<in>" "<out>/output.txt")` through `eval`, then reads `output.txt` back into the window.

## 💬 Example Consultations

All transcripts below are real output from a CLIPS 6.4.2 shell, run in the `Clips Expert Systems/` folder.

<details open>
<summary><b>1 · Family relations</b> (<code>p1 Another Solution.clp</code>)</summary>

```text
CLIPS> (load "p1 Another Solution.clp")
$***
TRUE
CLIPS> (reset)
CLIPS> (run)
Fact Added
Fact Added
Fact Added
Fact Added
Fact Added
Fact Added
CLIPS> (facts)
f-1     (father Ahmed Mohammed)
f-2     (father Hassan Ahmed)
f-3     (father Ali Sara)
f-4     (mother Mona Ali)
f-5     (parent Mona Ali)
f-6     (parent Ali Sara)
f-7     (grandmother Mona Sara)
f-8     (parent Hassan Ahmed)
f-9     (parent Ahmed Mohammed)
f-10    (grandfather Hassan Mohammed)
For a total of 10 facts.
```

Four `parent` facts, one `grandmother` and one `grandfather` were derived from the four initial facts.
</details>

<details open>
<summary><b>2 · Flag colours</b> (<code>p2.clp</code>)</summary>

```text
CLIPS> (load "p2.clp")
%$*
TRUE
CLIPS> (reset)
CLIPS> (assert (color red))
<Fact-8>
CLIPS> (run)
Italy have color red
Belgium have color red
United-States have color red
Egypt have color red
CLIPS> (assert (color blue))
<Fact-9>
CLIPS> (run)
Greece have color blue
Sweden have color blue
United-States have color blue
CLIPS> (assert (color purple))
<Fact-10>
CLIPS> (run)
CLIPS>
```
</details>

<details>
<summary><b>3 · GPA calculator</b> (<code>p3.clp</code>)</summary>

```text
CLIPS> (load "p3.clp")
!
TRUE
CLIPS> (calcGPA "input.txt" "output.txt")
TRUE
```

| `input.txt` | `output.txt` (written by CLIPS) |
|---|---|
| `Ahmed 10 9 13 7` | `Ahmed (10 9 13 7) 9.75` |
| `Ali 12 3 10 14` | `Ali (12 3 10 14) 9.75` |
| `Mohammed 8 10 12 10` | `Mohammed (8 10 12 10) 10.0` |
| `Mona 15 8 14 9` | `Mona (15 8 14 9) 11.5` |
| `Khaled 15 16 17 18` | `Khaled (15 16 17 18) 16.5` |

The generated file is byte-for-byte identical to the committed `output.txt`.
</details>

<details>
<summary><b>4 · Shape objects</b> (<code>p4.clp</code>, COOL)</summary>

```text
CLIPS> (make-instance sq1 of Square (ID S1) (color red) (length 4))
[sq1]
CLIPS> (make-instance rect1 of Rectangle (ID R1) (color blue) (length 6) (width 3))
[rect1]
CLIPS> (send [sq1] calcArea)
16
CLIPS> (send [sq1] calcPerimeter)
16
CLIPS> (send [rect1] calcArea)
18
CLIPS> (send [rect1] calcPerimeter)
18
CLIPS> (send [rect1] print)
[rect1] of Rectangle
(ID R1)
(color blue)
(width 3)
(length 6)
(area 18)
(perimeter 18)
```

`Square` and `Rectangle` inherit `ID` and `color` from `Shape`. Each handler computes the value and stores it in the instance's own `area` / `perimeter` slot with `put-`.
</details>

<details>
<summary><b>5 · Shape totals</b> (<code>p5.clp</code>, with the test facts from <code>all.clp</code>)</summary>

```text
CLIPS> (load "p5.clp")
%%%*
TRUE
CLIPS> (deffacts test (square (id A) (side-length 3)) (square (id B) (side-length 5)) (rectangle (id C) (width 2) (height 5)) (circle (id D) (radius 2)) (circle (id E) (radius 6)))
CLIPS> (reset)
CLIPS> (run)
Sum of Areas: 169.6
Sum of Perimeters: 96.24
```

9 + 25 + 10 + 12.56 + 113.04 = 169.6 and 12 + 20 + 14 + 12.56 + 37.68 = 96.24 (π is taken as 3.14).
</details>

<details>
<summary><b>6 · Person templates</b> (<code>p6.clp</code>)</summary>

```text
CLIPS> (batch* "p6.clp")
TRUE
CLIPS> (run)
parent of S is Hassan
parent of S is Khaled Ashraf
Mohamed have children greater than 3
Youssef have children greater than 3
Hassan have children greater than 3
Samah Moustafa have children greater than 3
CLIPS> (assert (child-name "Y"))
<Fact-7>
CLIPS> (run)
parent of Y is Mohamed
parent of Y is Youssef
```
</details>

## 📸 Screenshots

Captured from the running Swing application:

| Main menu | Flag colours | GPA calculator |
|:-:|:-:|:-:|
| <img src="assets/home.png" alt="Main menu" width="240" /> | <img src="assets/flags.png" alt="Flag colours window" width="250" /> | <img src="assets/gpa.png" alt="GPA calculator window" width="330" /> |

In the flag window, three colours have been inserted for a new country before **Assert Country**. The GPA window shows `output.txt` produced by `calcGPA` from the sample `input.txt`.

## 🛠️ Tech Stack

| Area | Technologies |
|---|---|
| **Rule engine** | CLIPS 6.3 / 6.4, deftemplate, deffacts, defrule, deffunction + file I/O, fact-set queries, COOL classes & message handlers |
| **GUI** | Java 11+, Java Swing, CLIPSJNI 0.5 (Java ↔ CLIPS bridge) |
| **IDE** | IntelliJ IDEA |

## 📁 Project Structure

```text
Expertify
├── Clips Expert Systems/           # the six CLIPS systems (run in any CLIPS shell)
│   ├── p1.clp … p6.clp
│   ├── p1 Another Solution.clp     # family relations with ordered facts + deffacts
│   ├── p2 Another Solution.clp     # flag colours with (readColor) keyboard input
│   ├── all.clp                     # all six problems in one file
│   └── input.txt / output.txt      # sample data for the GPA calculator
└── Source Code/                    # Java Swing front ends (IntelliJ IDEA project)
    ├── src/interfaces/
    │   ├── Main.java               # main menu (Home window)
    │   ├── CountriesFlagColors.java
    │   └── CalcGPA.java
    ├── p1.clp … p6.clp             # rule files loaded by the GUIs
    ├── CLIPSJNI.jar                # Java side of the CLIPS bridge (CLIPSJNI 0.5)
    └── CLIPSJNI.dll / CLIPSJNI32.dll / CLIPSJNI64.dll   # native bridge (Windows)
```

## 🚀 Getting Started

### Run the expert systems in CLIPS

Install [CLIPS](https://www.clipsrules.net/) (6.3 or 6.4), then start it in the rules folder:

```bash
git clone https://github.com/KhaledAshrafH/Expertify.git
cd "Expertify/Clips Expert Systems"
clips
```

| System | Commands |
|---|---|
| Family relations | `(load "p1 Another Solution.clp")` `(reset)` `(run)` `(facts)` |
| Flag colours | `(load "p2.clp")` `(reset)` `(assert (color red))` `(run)` |
| GPA calculator | `(load "p3.clp")` `(calcGPA "input.txt" "output.txt")` |
| Shape objects | `(load "p4.clp")` then `make-instance` and `send` as in the example above |
| Shape totals | `(load "p5.clp")`, add `square` / `rectangle` / `circle` facts, `(reset)` `(run)` |
| Person templates | `(batch* "p6.clp")` `(run)` |

> [!NOTE]
> `p1.clp` and `p6.clp` add their facts with top-level `(assert …)` commands, which `load` does not execute. Use `(batch* "<file>")` for them. Do not call `(reset)` afterwards, because it removes facts that were asserted directly.

### Run the GUI (Windows)

The GUIs need **Java 11+** (`CalcGPA` uses `Path.of` and `Files.readString`) and the bundled native CLIPS bridge. Run them from `Source Code/`, because the rule files are loaded by relative path:

```bat
cd "Expertify\Source Code"
javac -cp CLIPSJNI.jar -d out\classes src\interfaces\*.java
java -cp "out\classes;CLIPSJNI.jar" -Djava.library.path=. interfaces.Main
```

`CLIPSJNI.dll` is a Windows x64 library. On Linux or macOS, use a CLIPSJNI native library built for your platform instead.

## 👥 Team

| Name | GitHub |
|---|---|
| Khaled Ashraf Hanafy | [@KhaledAshrafH](https://github.com/KhaledAshrafH) |
| Samah Moustafa Hussien | [@SamahMoustafa](https://github.com/SamahMoustafa) |

## 🙏 Acknowledgments

Built for the *Semantic Web* course at the Faculty of Computers and Artificial Intelligence, Cairo University. Thanks to **Prof. Abeer Elkorany** for her guidance throughout the course.

## 📄 License

Distributed under the **MIT License**. See [`LICENSE.md`](LICENSE.md) for details.

---

<div align="center">
  <sub>Built by <a href="https://github.com/KhaledAshrafH">Khaled Ashraf</a> &nbsp;·&nbsp; <a href="https://khaledashraf.vercel.app/en">Portfolio</a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/5aleda4rf">LinkedIn</a></sub>
  <br />
  <sub>If you find this project useful, consider giving it a ⭐</sub>
</div>
