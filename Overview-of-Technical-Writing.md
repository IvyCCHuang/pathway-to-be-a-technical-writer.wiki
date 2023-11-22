# Process of Technical Writing

```mermaid

sequenceDiagram

participant A as Preparation
participant B as Beginning
participant C as Completion
participant D as After-sales Service

A->>B: Planning & Researching

B->>C: Drafting

Note right of B: Peer Review

loop Revising
    B-->C: logical flow <br/>factual accuracy <br/>language clarity
end

loop Rewriting (if needed)
    C->>B: BAD Case: Rewrite the draft.
    C->>A: WORSE Case: Start from research again.
end

B->>C: Proofreading: <br/>errors in grammar, <br/>syntax, and formatting

C->>D: Finalizing
C->>D: Publishing
D-->>D: Collecting Feedback
D-->>D: Document Updates

```

## Preparation

To maintain consistency and clarity, we need to bear in mind the following points at the preparation phase. 

```mermaid

graph 

A(Branding)==>|consistent style & info|A1(voice & tone)<==>A2[/Check info with goals/]
A2-.-Aa[/Read old logs/]
A2-.-Ab[/Run A micro Content Audit/]
A2-.-Ac[/Competitors/]

B(认清观众)
C(Finding Topics To Write About)
C---Ca(Competitive Analysis)
C---Cb(Keyword Research)
C---Cc(Make sure it's interesting)

D(调研)
E(Create A Strong, Enticing Headline)
F(Consider Visual Content)

```




***
# Reference

- [Board Infinity](https://www.coursera.org/instructor/board-infinity): [Introduction to Technical Writing](https://www.coursera.org/learn/technical-writing-introduction)