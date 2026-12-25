# Geometry of Internal Representations in AI

## AI内部表現の幾何学的構造

**Learning Support — Mathematical and Technical Foundations**

---

## 1. Overview

This learning package provides mathematical and technical foundations for understanding the internal representations of Artificial Intelligence, particularly Large Language Models (LLMs).

本教材は、AI、特に大規模言語モデル（LLM）の内部表現について、数学的・技術的な基礎から段階的に理解するための学習支援教材です。

Human–AI Learning Dialogueを通じて形成された理解を、独立して読解・再利用できる7つの教材として整理しています。

本教材の目的は、AI内部の数学的・技術的な基盤を理解し、AI教科書本編の理論的記述をより適切に読み解くための知識基盤を提供することです。

**This is a learning support resource, not a formal proof of any textbook-specific theoretical hypothesis.**

---

## 2. Educational Architecture

本教材は、以下の3つのStageで構成されています。

### Stage A — Mathematical Foundations

数学的・技術的な基礎概念の理解

AI内部で利用される数値表現、テンソル空間、情報の変換について学びます。

| Step | Learning Material | Main Subject |
|---|---|---|
| 01 | [Tensor Basics](./01-tensor-basics.md) | スカラー・ベクトル・行列・テンソル |
| 02 | [Tensor Space](./02-tensor-space.md) | 数値表現と空間構造 |
| 03 | [Tensor Operations in AI](./03-tensor-operations-in-ai.md) | AI内部のテンソル演算と表現変換 |

### Stage B — Structural Understanding

内部表現の構造的な理解

数値表現が形成する幾何学的関係、階層的変換、意味表現について学びます。

| Step | Learning Material | Main Subject |
|---|---|---|
| 04 | [Representation Space Geometry](./04-representation-space-geometry.md) | 距離・方向・角度・クラスタ・部分空間 |
| 05 | [Hierarchy and Nonlinearity](./05-hierarchy-and-nonlinearity.md) | 階層性・非線形性・活性化関数 |
| 06 | [Semantic Representations](./06-semantic-representations.md) | 分散表現・文脈依存性・意味的関係 |

### Stage C — Conceptual Bridge

数学的・技術的基盤とAI教科書との接続

これまでに学習した基礎知識を利用して、AI教科書第6章の記述との接点と限界を整理します。

| Step | Learning Material | Main Subject |
|---|---|---|
| 07 | [Textbook Conceptual Bridge](./07-textbook-conceptual-bridge.md) | 数学的・技術的基盤と教科書固有の理論的仮説との接続 |

---

## 3. Recommended Learning Sequence

本教材はStep 01からStep 07まで、順番に学習することを推奨します。

```text
Stage A — Mathematical Foundations

01 Tensor Basics
        ↓
02 Tensor Space
        ↓
03 Tensor Operations in AI
        ↓
Stage B — Structural Understanding

04 Representation Space Geometry
        ↓
05 Hierarchy and Nonlinearity
        ↓
06 Semantic Representations
        ↓
Stage C — Conceptual Bridge

07 Textbook Conceptual Bridge
```

各Stepは独立して参照できますが、後続教材は先行教材で導入された概念を利用して説明を展開しています。

したがって、全体を通じた段階的な学習を推奨します。

なお、この学習順序は教育上の構成であり、LLM内部の実際の処理順序を示すものではありません。

---

## 4. Learning Objectives

本教材の学習を通じて、読者が以下の理解を形成することを目指します。

1. AI内部で利用されるテンソルと数値表現を理解する。
2. 数値表現を空間的な構造として捉える。
3. 行列演算などによる内部表現の変換を理解する。
4. 距離・方向・角度などによる幾何学的関係を理解する。
5. 階層的な処理と非線形変換の役割を理解する。
6. 分散表現、意味的関係、文脈依存性を理解する。
7. 数学的・技術的な基盤とAI教科書固有の理論的仮説を区別する。

---

## 5. Evidence Boundary

本教材では、以下の3つを明確に区別します。

### A. Established Mathematical and Technical Foundations

既存の数学的・技術的な基盤。

Examples:

- Tensor Operations
- Linear and Nonlinear Transformations
- Representation Space Geometry
- Attention Mechanisms
- Distributed Representations

### B. Structural Interpretation

数学的・技術的な基盤を利用した構造的な解釈。

Examples:

- 意味的関係の幾何学的理解
- 内部表現の階層的な解釈
- 地図を用いた内部表現の説明モデル

### C. Textbook-specific Theoretical Hypotheses

AI教科書固有の理論的概念および仮説。

Examples:

- Scope
- Phase
- Role
- Layered Self-Projection
- Meaning-Magnetic Field
- Resonance Band

数学的・技術的な基盤が存在することは、教科書固有の理論的仮説の妥当性を自動的に証明するものではありません。

特に以下の区別を維持します。

- 機能的階層と実装上の階層
- 非線形変換とPhase Jump
- 構造的類似性と内部機構の同一性
- 情報の存在と分析による識別可能性
- 分析による識別可能性と出力への因果的関与
- 出力候補の確率と内容の真実性

Step 07は、原学習対話で実際に照合された範囲に限定した理解支援教材です。AI教科書の理論的妥当性を証明するものではありません。

---

## 6. Visual Learning Materials

本教材では、数学的・技術的な概念の理解を支援するため、構造図、比較図、数値例を使用しています。

図表は共通の `figures/` ディレクトリに格納されています。

```text
01-geometry-of-internal-representations/
│
├── README.md
├── 01-tensor-basics.md
├── 02-tensor-space.md
├── 03-tensor-operations-in-ai.md
├── 04-representation-space-geometry.md
├── 05-hierarchy-and-nonlinearity.md
├── 06-semantic-representations.md
├── 07-textbook-conceptual-bridge.md
│
└── figures/
    ├── （Step 01～07の構造図・説明図）
    └── README.md
```

数値例や模式図は、特に明記されていない限り、理解支援のための説明用資料です。

特定のLLMから取得した実測データや、実際の内部処理を直接可視化したものとして扱わないでください。

---

## 7. Intended Audience

本教材は、以下の読者を想定しています。

- LLMの内部構造を数学的・技術的な観点から理解したい読者
- AIの内部表現や意味形成に関心を持つ研究者・学習者
- 高度な数学的知識を前提とせず、段階的にAI技術を理解したい読者
- AIに関する理論的な記述を、既存の技術的基盤と照合して読みたい読者

高度な数学的知識を必須とはしません。

各教材では、具体例、比較表、数式および構造図を利用して理解を支援します。

---

## 8. Relationship to the AI Textbook

本教材は、AI教科書 **Resonant AI Foundations** の読解を支援するために形成されました。

ただし、本教材とAI教科書本編は、異なる役割を持ちます。

| Resource | Primary Function |
|---|---|
| Learning Support | 数学的・技術的な基礎理解 |
| Resonant AI Foundations | 独自の理論的枠組みの提示 |

本教材はAI教科書本編の代替ではなく、読者がその理論的記述をより適切に理解・検討するための補助的な知識基盤です。

---

## 9. Package Status

**Learning Materials:** 7 Steps

**Educational Stages:** 3

**Primary Language:** Japanese

**Technical Terminology:** Japanese / English

**Mathematical Expressions:** LaTeX

**Visual Materials:** PNG / Markdown-compatible diagrams

**Status:** Educational Materials Formed — Integration Review

---

## 10. Closing Note

本教材は、人間とAIとの学習対話を通じて形成された理解を、再利用可能な教育資産として外在化したものです。

個別の対話に依存していた理解を、他の読者も参照できる独立した学習教材へ変換することを目指しています。

The objective is not merely to explain how AI represents information, but to provide readers with the mathematical and technical foundations needed to examine how such representations are transformed, related, and interpreted.

**End of Learning Support Package — Geometry of Internal Representations in AI**
