<div align="center">
  <h1>Social Payment Parser</h1>
  <p><strong>🧾 Read a delimited payment file and write one total per social number.</strong></p>
  <p>
    <a href="#input-and-output">📥 Sample data</a> ·
    <a href="#run">▶️ Run</a> ·
    <a href="#implementation">🧩 Implementation</a> ·
    <a href="https://github.com/Sunagatov/SocialPaymentParcer/issues">🐛 Issues</a>
  </p>
  <p>
    <a href="src/main/java/com/zufar/socialpaymentparcer/App.java"><img alt="Java" src="https://img.shields.io/badge/Java-B45309?style=flat-square"></a>
    <a href="pom.xml"><img alt="Maven" src="https://img.shields.io/badge/Maven-245CA6?style=flat-square"></a>
  </p>
  <p>
    <a href="https://github.com/Sunagatov/SocialPaymentParcer/releases/latest"><img src="https://img.shields.io/github/v/release/Sunagatov/SocialPaymentParcer?style=flat-square&amp;logo=github&amp;label=Release" alt="Latest release"></a>
  </p>
  <p>
    <a href="https://buymeacoffee.com/lucky_1uck">
      <img src="https://img.shields.io/badge/Support_the_project-FFDD00?style=for-the-badge&amp;logo=buymeacoffee&amp;logoColor=black" alt="Support the project" width="260" height="40">
    </a>
  </p>
</div>

> 🕰️ **2020 project.** The instructions use the original toolchain. Use an isolated local environment.

<a name="release-files"></a>

## 📦 Release downloads

[Download the JAR](https://github.com/Sunagatov/SocialPaymentParcer/releases/download/v2026.12.15/SocialPaymentParcer-2026.12.15.jar) · [Release notes](https://github.com/Sunagatov/SocialPaymentParcer/releases/latest) · [SHA256SUMS](https://github.com/Sunagatov/SocialPaymentParcer/releases/download/v2026.12.15/SHA256SUMS)

Run `java -jar SocialPaymentParcer-2026.12.15.jar input.txt output.txt ";"` with Java 8. Use synthetic data. The three sample records produced two totals of 24 and 8. Compare rows by identifier because output order varies.

## 🧮 Verify the example

The [sample input](#input-and-output) contains three rows but just two identifiers. The two payments for `123456` add up to **24**, while `123457` keeps its single payment of **8**. The output should therefore contain two rows with a combined total of **32**.

Compare results by identifier because [the parser](src/main/java/com/zufar/socialpaymentparcer/App.java) uses a hash map. For a larger fixture, vary the number of unique identifiers separately from the number of rows to see what drives memory use.

## Input and output

Each input line contains a social number and an amount separated by a delimiter:

```text
123456;10.00
123457;8.00
123456;14.00
```

The output contains one total per social number; row order is unspecified:

```text
123456;24.0
123457;8.0
```

## Run

Install JDK 8 or newer and Maven. From the repository root:

```bash
mvn package
java -cp target/classes com.zufar.socialpaymentparcer.App input.txt output.txt ";"
```

The arguments are, in order: **input file**, **output file**, **separator**.
Quote the separator so the shell passes it as one argument. It is interpreted
as a Java regular expression by `String.split`.

## Implementation

[App.java](src/main/java/com/zufar/socialpaymentparcer/App.java) reads input with
`Files.lines`, merges totals into a `HashMap`, then writes the aggregate output.
Input is streamed, but memory still grows with the number of distinct social
numbers. Amounts currently use `Double`, and output is not formatted to two
decimal places.

The [original Russian task](readme.txt) asks for processing input and output
larger than memory. The current implementation requires enough
memory for the distinct social numbers and their totals.
