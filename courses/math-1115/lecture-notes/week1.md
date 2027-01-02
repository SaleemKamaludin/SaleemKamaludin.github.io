---
layout: page
title: Topic 1 — Types of Numbers
math: true
permalink: /courses/math-1115/lecture-notes/week-1/
---

<!-- TEMP: page-level MathJax to prove it works -->
<script>
  window.MathJax = {
    tex: {
      inlineMath: [['$', '$'], ['\\(', '\\)']],
      displayMath: [['$$','$$'], ['\\[','\\]']],
      processEscapes: true,
      tags: 'ams'
    },
    svg: { fontCache: 'global' }
  };
</script>
<script id="MathJax-script" async
  src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-svg.js"></script>


<!-- MATH1115-TOPIC-INTRO-MODERNIZED -->

<div style="border-left:3px solid #64748b;
            background:rgba(128,128,128,.05);
            border-radius:0 8px 8px 0;
            padding:.9rem 1.1rem;
            margin:1rem 0 1.8rem;">

  <p style="margin:0 0 .5rem;">
    <strong>From sets to number systems</strong>
  </p>

  <p style="margin:0;">
    We begin with the language of sets and use it to
    describe and classify natural, integer, rational,
    irrational, real, and complex numbers.
  </p>

</div>

### Sets and Notation

<!-- MATH1115-BASIC-TERMS-CARDS -->

<p>
We first establish the notation used to describe sets and their elements.
</p>

<section class="definition" style="border:1px solid rgba(128,128,128,.25);border-radius:12px;padding:1rem 1.15rem;margin:1rem 0;">

  <div style="display:flex;align-items:center;gap:.65rem;margin-bottom:.85rem;flex-wrap:wrap;">
    <span style="border:1px solid rgba(128,128,128,.3);border-radius:20px;padding:.2rem .65rem;font-size:.8rem;">Definition</span>
    <strong>Natural numbers</strong>
  </div>

  <p>The symbol \( \mathbb{N} \) denotes the set of natural numbers:</p>

  <div style="text-align:center;margin:1rem 0;">
  \[
  \mathbb{N}=\{0,1,2,3,\ldots\}.
  \]
  </div>

</section>

<section class="definition" style="border:1px solid rgba(128,128,128,.25);border-radius:12px;padding:1rem 1.15rem;margin:1rem 0;">

  <div style="display:flex;align-items:center;gap:.65rem;margin-bottom:.85rem;flex-wrap:wrap;">
    <span style="border:1px solid rgba(128,128,128,.3);border-radius:20px;padding:.2rem .65rem;font-size:.8rem;">Definition</span>
    <strong>Set-builder notation</strong>
  </div>

  <p>
    A set may be described by specifying a property that its elements
    satisfy. Within an understood universe, we write
  </p>

  <div style="text-align:center;margin:1rem 0;">
  \[
  \{\,x:x\text{ has property }P\,\}.
  \]
  </div>

</section>

<section class="example" style="border:1px solid rgba(128,128,128,.25);border-radius:12px;padding:1rem 1.15rem;margin:1rem 0;">

  <div style="display:flex;align-items:center;gap:.65rem;margin-bottom:.85rem;flex-wrap:wrap;">
    <span style="border:1px solid rgba(128,128,128,.3);border-radius:20px;padding:.2rem .65rem;font-size:.8rem;">Example</span>
    <strong>Natural numbers between 3 and 15</strong>
  </div>

  <p>
    The natural numbers strictly between \(3\) and \(15\)
    form the set
  </p>

  <div style="text-align:center;margin:1rem 0;">
  \[
  \begin{aligned}
  \{\,x\in\mathbb{N}:3<x<15\,\}
  &=\{4,5,6,7,\ldots,14\}.
  \end{aligned}
  \]
  </div>

</section>

### Sets: Fundamental Concepts

<!-- MATH1115-SETS-MODERNIZED -->

<p>
Sets provide a basic language for describing mathematical
objects and collections.
</p>

<section class="definition"
style="border:1px solid rgba(128,128,128,.25);border-radius:12px;padding:1rem 1.15rem;margin:1rem 0;">

  <div style="display:flex;align-items:center;gap:.65rem;margin-bottom:.85rem;flex-wrap:wrap;">
    <span style="border:1px solid rgba(128,128,128,.3);border-radius:20px;padding:.2rem .65rem;font-size:.8rem;">
      Definition
    </span>
    <strong>Set</strong>
  </div>

  <p>
    A <em>set</em> is a well-defined collection of distinct
    objects, called its <em>elements</em>.
  </p>

</section>

<section class="remark"
style="border:1px solid rgba(128,128,128,.25);border-radius:12px;padding:1rem 1.15rem;margin:1rem 0;">

  <div style="display:flex;align-items:center;gap:.65rem;margin-bottom:.85rem;flex-wrap:wrap;">
    <span style="border:1px solid rgba(128,128,128,.3);border-radius:20px;padding:.2rem .65rem;font-size:.8rem;">
      Remark
    </span>
    <strong>Notation</strong>
  </div>

  <p>
    Sets are usually denoted by capital letters such as
    \(A\), \(B\), and \(C\). When listing their elements,
    we enclose them in braces \(\{\ \}\).
  </p>

</section>

<section class="example"
style="border:1px solid rgba(128,128,128,.25);border-radius:12px;padding:1rem 1.15rem;margin:1rem 0;">

  <div style="display:flex;align-items:center;gap:.65rem;margin-bottom:.85rem;flex-wrap:wrap;">
    <span style="border:1px solid rgba(128,128,128,.3);border-radius:20px;padding:.2rem .65rem;font-size:.8rem;">
      Example
    </span>
    <strong>Listing the elements of a set</strong>
  </div>

  <p>Consider the set</p>

  <div style="text-align:center;margin:1rem 0;">
  \[
  A=\{0,1,2,3\}.
  \]
  </div>

  <p>
    This set contains four elements: \(0\), \(1\),
    \(2\), and \(3\). The order in which the elements
    are listed does not matter.
  </p>

</section>

---

<!-- MATH1115-MEMBERSHIP-MODERNIZED -->

<section class="definition"
style="border:1px solid rgba(128,128,128,.25);border-radius:12px;padding:1rem 1.15rem;margin:1.25rem 0;">

  <div style="display:flex;align-items:center;gap:.65rem;margin-bottom:1rem;flex-wrap:wrap;">
    <span style="border:1px solid rgba(128,128,128,.3);border-radius:20px;padding:.2rem .65rem;font-size:.8rem;">
      Definition
    </span>
    <strong>Set membership</strong>
  </div>

  <p>Let \(A\) be a set and let \(x\) be an object.</p>

  <div style="margin:1rem 0;">

    <div style="display:flex;align-items:center;gap:1.2rem;margin-bottom:.85rem;">
      <div style="min-width:90px;text-align:center;border:1px solid rgba(128,128,128,.18);border-radius:8px;padding:.6rem;">
        \(x\in A\)
      </div>
      <div>
        \(x\) is an element of \(A\).
      </div>
    </div>

    <div style="display:flex;align-items:center;gap:1.2rem;">
      <div style="min-width:90px;text-align:center;border:1px solid rgba(128,128,128,.18);border-radius:8px;padding:.6rem;">
        \(x\notin A\)
      </div>
      <div>
        \(x\) is not an element of \(A\).
      </div>
    </div>

  </div>

</section>

<section class="example"
style="border:1px solid rgba(128,128,128,.25);border-radius:12px;padding:1rem 1.15rem;margin:1.25rem 0;">

  <div style="display:flex;align-items:center;gap:.65rem;margin-bottom:1rem;flex-wrap:wrap;">
    <span style="border:1px solid rgba(128,128,128,.3);border-radius:20px;padding:.2rem .65rem;font-size:.8rem;">
      Example
    </span>
    <strong>Elements of a set</strong>
  </div>

  <p>Consider the set</p>

  <div style="text-align:center;margin:1rem 0;">
  \[
  A=\{2,4,6,8\}.
  \]
  </div>

  <p>
    Since \(4\) belongs to \(A\), but \(5\) does not,
    we write
  </p>

  <div style="text-align:center;margin:1rem 0;">
  \[
  4\in A
  \qquad\text{and}\qquad
  5\notin A.
  \]
  </div>

</section>


---

<!-- MATH1115-MEMBERSHIP-CONTEXT-EXAMPLE -->
<section class="example" style="border:1px solid rgba(128,128,128,.25);border-radius:12px;padding:1rem 1.15rem;margin:1.25rem 0;">

  <div style="display:flex;align-items:center;gap:.65rem;margin-bottom:1rem;flex-wrap:wrap;">
    <span style="border:1px solid rgba(128,128,128,.3);border-radius:20px;padding:.2rem .65rem;font-size:.8rem;">Example</span>
    <strong>Checking set membership</strong>
  </div>

  <p>Consider the set</p>

  \[
  A=\{1,2,3,4,5\}.
  \]

  <p>
    Since \(3\) belongs to \(A\), whereas \(7\) does not,
    we write
  </p>

  <div style="background:rgba(128,128,128,.06);border-radius:8px;padding:.75rem;text-align:center;margin:1rem 0;">
    \[
    3\in A\qquad\text{and}\qquad7\notin A.
    \]
  </div>

</section>

### The Empty Set and Infinite Sets

<!-- MATH1115-EMPTY-INFINITE-MODERNIZED -->

<section class="definition"
style="border:1px solid rgba(128,128,128,.25);border-radius:12px;padding:1rem 1.15rem;margin:1.25rem 0;">

  <div style="display:flex;align-items:center;gap:.65rem;margin-bottom:1rem;flex-wrap:wrap;">
    <span style="border:1px solid rgba(128,128,128,.3);border-radius:20px;padding:.2rem .65rem;font-size:.8rem;">
      Definition
    </span>
    <strong>The empty set</strong>
  </div>

  <p>
    The <em>empty set</em> is the set containing no elements.
    It is denoted by \( \varnothing \) or \( \{\} \).
  </p>

  \[
  |\varnothing|=0.
  \]

</section>

<section class="definition"
style="border:1px solid rgba(128,128,128,.25);border-radius:12px;padding:1rem 1.15rem;margin:1.25rem 0;">

  <div style="display:flex;align-items:center;gap:.65rem;margin-bottom:1rem;flex-wrap:wrap;">
    <span style="border:1px solid rgba(128,128,128,.3);border-radius:20px;padding:.2rem .65rem;font-size:.8rem;">
      Definition
    </span>
    <strong>Finite and infinite sets</strong>
  </div>

  <p>
    A set is <em>finite</em> if it contains a finite number
    of elements. A set is <em>infinite</em> if it is not finite.
  </p>

</section>

<section class="example"
style="border:1px solid rgba(128,128,128,.25);border-radius:12px;padding:1rem 1.15rem;margin:1.25rem 0;">

  <div style="display:flex;align-items:center;gap:.65rem;margin-bottom:1rem;flex-wrap:wrap;">
    <span style="border:1px solid rgba(128,128,128,.3);border-radius:20px;padding:.2rem .65rem;font-size:.8rem;">
      Example
    </span>
    <strong>Finite and infinite sets</strong>
  </div>

  <p>Consider the following sets:</p>

  <div style="text-align:center;margin:1rem 0;">
  \[
  A=\{1,2,3,4,5\}
  \]
  </div>

  <div style="text-align:center;margin:1rem 0;">
  \[
  \mathbb{N}=\{0,1,2,3,4,5,\ldots\}.
  \]
  </div>

  <p>
    The set \(A\) is finite, since it contains exactly
    five elements. In particular, \( |A|=5 \).
  </p>

  <p>
    The set \(\mathbb{N}\) is infinite, since the natural
    numbers continue indefinitely.
  </p>

  <p>
    The dots \(\ldots\), called an <em>ellipsis</em>,
    indicate that the list continues according to the
    same pattern.
  </p>

</section>

### Set-builder Notation

<!-- MATH1115-SETBUILDER-MODERNIZED -->

<section class="definition"
style="border:1px solid rgba(128,128,128,.25);border-radius:12px;padding:1rem 1.15rem;margin:1.25rem 0;">

  <div style="display:flex;align-items:center;gap:.65rem;margin-bottom:1rem;flex-wrap:wrap;">
    <span style="border:1px solid rgba(128,128,128,.3);border-radius:20px;padding:.2rem .65rem;font-size:.8rem;">
      Definition
    </span>
    <strong>Set-builder notation</strong>
  </div>

  <p>
    Set-builder notation describes a set by specifying a
    condition that its elements must satisfy. We write
  </p>

  <div style="text-align:center;margin:1rem 0;">
  \[
  A=\{x\in U\mid P(x)\},
  \]
  </div>

  <p>
    where \(U\) is the universal set under consideration
    and \(P(x)\) is a property of \(x\).
  </p>

  <p>
    The vertical bar \(\mid\) is read as
    <em>"such that"</em>.
  </p>

</section>

<section class="example"
style="border:1px solid rgba(128,128,128,.25);border-radius:12px;padding:1rem 1.15rem;margin:1.25rem 0;">

  <div style="display:flex;align-items:center;gap:.65rem;margin-bottom:1rem;flex-wrap:wrap;">
    <span style="border:1px solid rgba(128,128,128,.3);border-radius:20px;padding:.2rem .65rem;font-size:.8rem;">
      Example
    </span>
    <strong>Natural numbers between 3 and 15</strong>
  </div>

  <p>
    Express the set of natural numbers strictly between
    \(3\) and \(15\) using set-builder notation.
  </p>

  <div style="background:rgba(128,128,128,.06);border-radius:8px;padding:1rem;text-align:center;margin:1rem 0;">
  \[
  \begin{aligned}
  A&=\{x\in\mathbb{N}\mid 3<x<15\}\\
   &=\{4,5,6,7,\ldots,14\}.
  \end{aligned}
  \]
  </div>

  <p>
    Since both inequalities are strict, neither \(3\)
    nor \(15\) belongs to \(A\).
  </p>

</section>

## Subsets

<!-- MATH1115-SUBSETS-MODERNIZED -->

<section class="definition"
style="border:1px solid rgba(128,128,128,.25);border-radius:12px;padding:1rem 1.15rem;margin:1.25rem 0;">

  <div style="display:flex;align-items:center;gap:.65rem;margin-bottom:1rem;flex-wrap:wrap;">
    <span style="border:1px solid rgba(128,128,128,.3);border-radius:20px;padding:.2rem .65rem;font-size:.8rem;">Definition</span>
    <strong>Subset</strong>
  </div>

  <p>
    Let \(A\) and \(B\) be sets. We say that \(B\)
    is a <em>subset</em> of \(A\) if every element
    of \(B\) is also an element of \(A\).
  </p>

  <div style="text-align:center;margin:1rem 0;">
  \[
  B\subseteq A
  \iff
  \forall x\,(x\in B\Rightarrow x\in A).
  \]
  </div>

</section>

<section class="definition"
style="border:1px solid rgba(128,128,128,.25);border-radius:12px;padding:1rem 1.15rem;margin:1.25rem 0;">

  <div style="display:flex;align-items:center;gap:.65rem;margin-bottom:1rem;flex-wrap:wrap;">
    <span style="border:1px solid rgba(128,128,128,.3);border-radius:20px;padding:.2rem .65rem;font-size:.8rem;">Definition</span>
    <strong>Proper subset</strong>
  </div>

  <p>
    The set \(B\) is a <em>proper subset</em> of
    \(A\) if \(B\subseteq A\), but \(B\ne A\).
  </p>

  <div style="text-align:center;margin:1rem 0;">
  \[
  B\subsetneq A
  \iff
  B\subseteq A\text{ and }B\ne A.
  \]
  </div>

  <p>
    Equivalently, every element of \(B\) belongs
    to \(A\), but at least one element of \(A\)
    does not belong to \(B\).
  </p>

</section>

<section class="remark"
style="border:1px solid rgba(128,128,128,.25);border-radius:12px;padding:1rem 1.15rem;margin:1.25rem 0;">

  <div style="display:flex;align-items:center;gap:.65rem;margin-bottom:1rem;flex-wrap:wrap;">
    <span style="border:1px solid rgba(128,128,128,.3);border-radius:20px;padding:.2rem .65rem;font-size:.8rem;">Remark</span>
    <strong>Equality of sets</strong>
  </div>

  <p>
    Two sets are equal if and only if they contain
    exactly the same elements. Thus,
  </p>

  <div style="text-align:center;margin:1rem 0;">
  \[
  A=B
  \iff
  A\subseteq B\text{ and }B\subseteq A.
  \]
  </div>

</section>

<section class="example"
style="border:1px solid rgba(128,128,128,.25);border-radius:12px;padding:1rem 1.15rem;margin:1.25rem 0;">

  <div style="display:flex;align-items:center;gap:.65rem;margin-bottom:1rem;flex-wrap:wrap;">
    <span style="border:1px solid rgba(128,128,128,.3);border-radius:20px;padding:.2rem .65rem;font-size:.8rem;">Example</span>
    <strong>Identifying subsets</strong>
  </div>

  <p>Consider the sets</p>

  <div style="text-align:center;margin:1rem 0;">
  \[
  \begin{aligned}
  A&=\{1,2,3,4\},\\
  B&=\{1,3\},\\
  C&=\{1,2,3,4\},\\
  D&=\{1,5\}.
  \end{aligned}
  \]
  </div>

  <p>We observe that:</p>

  <ol style="padding-left:1.5rem;">
    <li>
      \(B\subsetneq A\), since every element
      of \(B\) belongs to \(A\), but \(B\ne A\).
    </li>
    <li>
      \(C=A\), since both sets contain exactly
      the same elements.
    </li>
    <li>
      \(D\not\subseteq A\), since
      \(5\in D\) but \(5\notin A\).
    </li>
  </ol>

</section>

## Set Operations

<!-- MATH1115-SET-OPERATIONS-MODERNIZED -->

<style>
#math1115-setops .concept-card {
    border: 1px solid rgba(128,128,128,.25);
    border-radius: 12px;
    padding: 1rem 1.15rem;
    margin: 1.25rem 0;
}

#math1115-setops .concept-header {
    display: flex;
    align-items: center;
    flex-wrap: wrap;
    gap: .65rem;
    margin-bottom: 1rem;
}

#math1115-setops .concept-label {
    border: 1px solid rgba(128,128,128,.3);
    border-radius: 20px;
    padding: .2rem .65rem;
    font-size: .8rem;
}

#math1115-setops .math-box {
    background: rgba(128,128,128,.06);
    border-radius: 8px;
    padding: 1rem;
    margin: 1rem 0;
}
</style>

<div id="math1115-setops">

<p>
Let \(A\) and \(B\) be subsets of a universal set \(U\).
</p>

<section class="concept-card definition">

  <div class="concept-header">
    <span class="concept-label">Definition</span>
    <strong>Union of sets</strong>
  </div>

  <p>
    The <em>union</em> of \(A\) and \(B\) consists of
    all elements that belong to \(A\), to \(B\), or to both.
  </p>

  <div class="math-box">
  \[
  A\cup B
  =
  \{x\in U:x\in A\text{ or }x\in B\}.
  \]
  </div>

</section>

<section class="concept-card definition">

  <div class="concept-header">
    <span class="concept-label">Definition</span>
    <strong>Intersection of sets</strong>
  </div>

  <p>
    The <em>intersection</em> of \(A\) and \(B\)
    consists of all elements common to both sets.
  </p>

  <div class="math-box">
  \[
  A\cap B
  =
  \{x\in U:x\in A\text{ and }x\in B\}.
  \]
  </div>

</section>

<section class="concept-card definition">

  <div class="concept-header">
    <span class="concept-label">Definition</span>
    <strong>Difference of sets</strong>
  </div>

  <p>
    The <em>difference</em> of \(A\) and \(B\),
    written \(A\setminus B\), consists of the
    elements of \(A\) that do not belong to \(B\).
  </p>

  <div class="math-box">
  \[
  A\setminus B
  =
  \{x\in U:x\in A\text{ and }x\notin B\}.
  \]
  </div>

</section>

<section class="concept-card example">

  <div class="concept-header">
    <span class="concept-label">Example</span>
    <strong>Finding unions, intersections and differences</strong>
  </div>

  <p>Let</p>

  \[
  A=\{1,2,4,6\},
  \qquad
  B=\{2,3,6,7\}.
  \]

  <p>Then</p>

  <div class="math-box">
  \[
  \begin{aligned}
  A\cup B
    &=\{1,2,3,4,6,7\},\\[6pt]
  A\cap B
    &=\{2,6\},\\[6pt]
  A\setminus B
    &=\{1,4\}.
  \end{aligned}
  \]
  </div>

  <p>
    Notice that \(A\setminus B\) contains only
    the elements belonging to \(A\) but not to \(B\).
  </p>

</section>

</div>

## Venn Diagrams

<!-- MATH1115-VENN-MODERNIZED -->

<section class="definition"
style="border:1px solid rgba(128,128,128,.25);border-radius:12px;padding:1rem 1.15rem;margin:1.25rem 0;">

  <div style="display:flex;align-items:center;gap:.65rem;margin-bottom:1rem;flex-wrap:wrap;">
    <span style="border:1px solid rgba(128,128,128,.3);border-radius:20px;padding:.2rem .65rem;font-size:.8rem;">Definition</span>
    <strong>Venn diagram</strong>
  </div>

  <p>
    A <em>Venn diagram</em> represents sets as regions
    in a plane. The universal set is represented by a
    rectangle, while its subsets are commonly represented
    by overlapping circles.
  </p>

</section>

<section class="example"
style="border:1px solid rgba(128,128,128,.25);border-radius:12px;padding:1rem 1.15rem;margin:1.25rem 0;">

  <div style="display:flex;align-items:center;gap:.65rem;margin-bottom:1rem;flex-wrap:wrap;">
    <span style="border:1px solid rgba(128,128,128,.3);border-radius:20px;padding:.2rem .65rem;font-size:.8rem;">Example</span>
    <strong>Representing two sets</strong>
  </div>

  <p>Let</p>

  \[
  \begin{aligned}
  U&=\{1,2,\ldots,10\},\\
  A&=\{2,3,4,5,6\},\\
  B&=\{5,6,7,9,10\}.
  \end{aligned}
  \]

  <p>
    The following Venn diagram shows the distribution
    of elements among the two sets.
  </p>

  <div style="max-width:760px;margin:1.25rem auto;">

    <svg xmlns="http://www.w3.org/2000/svg"
         viewBox="0 0 760 400"
         role="img"
         aria-label="Two-set Venn diagram with elements 1 and 8 outside both circles"
         style="width:100%;height:auto;display:block;">

      <rect x="20" y="25" width="720" height="350"
            rx="8" fill="none"
            stroke="currentColor"
            stroke-width="2"
            stroke-opacity=".6"/>

      <circle cx="310" cy="218" r="130"
              fill="#3b82f6"
              fill-opacity=".08"
              stroke="#4889d5"
              stroke-width="2.5"/>

      <circle cx="464" cy="218" r="130"
              fill="#10b981"
              fill-opacity=".08"
              stroke="#2ca883"
              stroke-width="2.5"/>

      <g font-family="Arial, sans-serif"
         fill="currentColor" text-anchor="middle">

        <text x="135" y="58" font-size="19">
          U = {1, 2, ..., 10}
        </text>

        <text x="302" y="80" font-size="22">A</text>
        <text x="472" y="80" font-size="22">B</text>

        <text x="252" y="224" font-size="22">2, 3, 4</text>
        <text x="387" y="224" font-size="22">5, 6</text>
        <text x="525" y="224" font-size="22">7, 9, 10</text>

        <text x="105" y="300" font-size="22">1, 8</text>

      </g>
    </svg>

  </div>

  <p>From the diagram, we obtain</p>

  <div style="background:rgba(128,128,128,.06);border-radius:8px;padding:1rem;margin:1rem 0;">

  \[
  \begin{aligned}
  A\cap B&=\{5,6\},\\[6pt]
  A\setminus B&=\{2,3,4\},\\[6pt]
  B\setminus A&=\{7,9,10\},\\[6pt]
  U\setminus(A\cup B)&=\{1,8\}.
  \end{aligned}
  \]

  </div>

  <p>
    Notice that \(1\) and \(8\) belong to the universal
    set but are outside both circles.
  </p>

</section>

## The Number Systems {#sec-number-systems}

<!-- MATH1115-NUMBER-HIERARCHY-REMARK -->

<p>
Numbers used in mathematics form an expanding hierarchy.
Each larger number system contains the previous one and
introduces additional kinds of numbers.
</p>

<section class="remark"
style="border:1px solid rgba(128,128,128,.25);border-radius:12px;padding:1rem 1.15rem;margin:1.25rem 0;">

  <div style="display:flex;align-items:center;gap:.65rem;margin-bottom:1rem;flex-wrap:wrap;">
    <span style="border:1px solid rgba(128,128,128,.3);border-radius:20px;padding:.2rem .65rem;font-size:.8rem;">
      Remark
    </span>
    <strong>Hierarchy of number systems</strong>
  </div>

  <p>
    The familiar number systems are related by
  </p>

  <div style="background:rgba(128,128,128,.06);border-radius:8px;padding:1rem;margin:1rem 0;text-align:center;overflow-x:auto;">

  \[
  \mathbb{N}\subsetneq\mathbb{Z}
  \subsetneq\mathbb{Q}
  \subsetneq\mathbb{R}
  \subsetneq\mathbb{C}.
  \]

  </div>

  <p>
    Here, \(\mathbb{N}=\{0,1,2,\ldots\}\), and
    the symbol \(\subsetneq\) denotes a
    <em>proper subset</em>. Thus, each number
    system is contained in the next, but the
    reverse inclusion does not hold.
  </p>

</section>

<!-- MATH1115-NUMBER-SYSTEMS-CARDS -->

<style>
#math1115-number-systems-detail .ns-card {
    border: 1px solid rgba(128,128,128,.25);
    border-radius: 12px;
    padding: 1rem 1.15rem;
    margin: 1.25rem 0;
}

#math1115-number-systems-detail .ns-header {
    display: flex;
    align-items: center;
    flex-wrap: wrap;
    gap: .65rem;
    margin-bottom: 1rem;
}

#math1115-number-systems-detail .ns-label {
    border: 1px solid rgba(128,128,128,.3);
    border-radius: 20px;
    padding: .2rem .65rem;
    font-size: .8rem;
}

#math1115-number-systems-detail .ns-math {
    background: rgba(128,128,128,.06);
    border-radius: 8px;
    padding: 1rem;
    margin: 1rem 0;
    overflow-x: auto;
}
</style>

<div id="math1115-number-systems-detail">

<!-- NATURAL NUMBERS -->

<section class="ns-card definition">

  <div class="ns-header">
    <span class="ns-label">Definition</span>
    <strong>Natural numbers \(\mathbb{N}\)</strong>
  </div>

  <p>
    In these notes, the natural numbers consist of
    zero and the positive integers.
  </p>

  <div class="ns-math">
  \[
  \mathbb{N}=\{0,1,2,3,\ldots\}.
  \]
  </div>

  <p>
    The natural numbers are used for counting and
    describing nonnegative whole-number quantities.
  </p>

</section>

<!-- INTEGERS -->

<section class="ns-card definition">

  <div class="ns-header">
    <span class="ns-label">Definition</span>
    <strong>Integers \(\mathbb{Z}\)</strong>
  </div>

  <p>
    The integers consist of the natural numbers
    and their negative counterparts.
  </p>

  <div class="ns-math">
  \[
  \mathbb{Z}
  =
  \{\ldots,-3,-2,-1,0,1,2,3,\ldots\}.
  \]
  </div>

  <p>
    Every natural number is an integer, but not
    every integer is a natural number. Thus,
    \(\mathbb{N}\subsetneq\mathbb{Z}\).
  </p>

</section>

<!-- RATIONAL NUMBERS -->

<section class="ns-card definition">

  <div class="ns-header">
    <span class="ns-label">Definition</span>
    <strong>Rational numbers \(\mathbb{Q}\)</strong>
  </div>

  <p>
    A <em>rational number</em> is a number that
    can be expressed as a ratio of two integers,
    with a nonzero denominator.
  </p>

  <div class="ns-math">
  \[
  \mathbb{Q}
  =
  \left\{
  \frac{a}{b}
  \;\middle|\;
  a,b\in\mathbb{Z},\ b\ne0
  \right\}.
  \]
  </div>

  <p>For example,</p>

  \[
  -\frac78\in\mathbb{Q},
  \qquad
  3=\frac31\in\mathbb{Q}.
  \]

  <p>
    Since every integer \(n\) can be written as
    \(n=\frac{n}{1}\), we have
    \(\mathbb{Z}\subsetneq\mathbb{Q}\).
  </p>

</section>

<!-- IRRATIONAL NUMBERS -->

<section class="ns-card definition">

  <div class="ns-header">
    <span class="ns-label">Definition</span>
    <strong>Irrational numbers</strong>
  </div>

  <p>
    An <em>irrational number</em> is a real number
    that cannot be expressed as a ratio of two integers.
  </p>

  <div class="ns-math">
  \[
  \text{Irrational numbers}
  =
  \mathbb{R}\setminus\mathbb{Q}.
  \]
  </div>

  <p>Examples include</p>

  \[
  \sqrt2,\qquad \pi,\qquad e.
  \]

  <p>
    A rational number has a decimal expansion that
    terminates or eventually repeats. An irrational
    number has a decimal expansion that neither
    terminates nor eventually repeats.
  </p>

</section>

<!-- REAL NUMBERS -->

<section class="ns-card definition">

  <div class="ns-header">
    <span class="ns-label">Definition</span>
    <strong>Real numbers \(\mathbb{R}\)</strong>
  </div>

  <p>
    The real numbers consist of all rational and
    irrational numbers. Every real number
    corresponds to a point on the number line.
  </p>

  <div class="ns-math">
  \[
  \mathbb{R}
  =
  \mathbb{Q}\cup
  (\mathbb{R}\setminus\mathbb{Q}).
  \]
  </div>

  <p>
    For example, both \(\frac58\) and \(\sqrt2\)
    belong to \(\mathbb{R}\).
  </p>

</section>

<!-- COMPLEX NUMBERS -->

<section class="ns-card definition">

  <div class="ns-header">
    <span class="ns-label">Definition</span>
    <strong>Complex numbers \(\mathbb{C}\)</strong>
  </div>

  <p>
    A <em>complex number</em> is a number of the
    form \(a+bi\), where \(a,b\in\mathbb{R}\) and
    \(i\) is the imaginary unit satisfying
    \(i^2=-1\).
  </p>

  <div class="ns-math">
  \[
  \mathbb{C}
  =
  \{a+bi:a,b\in\mathbb{R}\}.
  \]
  </div>

  <p>
    When \(b=0\), the complex number \(a+bi\)
    reduces to the real number \(a\).
    Consequently, \(\mathbb{R}\subsetneq\mathbb{C}\).
  </p>

</section>

<!-- COMPLEX NUMBER EXAMPLE -->

<section class="ns-card example">

  <div class="ns-header">
    <span class="ns-label">Example</span>
    <strong>Real and imaginary parts</strong>
  </div>

  <p>Consider the complex number</p>

  \[
  z=3-4i.
  \]

  <p>Its real and imaginary parts are</p>

  <div class="ns-math">
  \[
  \operatorname{Re}(z)=3,
  \qquad
  \operatorname{Im}(z)=-4.
  \]
  </div>

  <p>
    Since the imaginary part is nonzero,
    \(z\notin\mathbb{R}\), although
    \(z\in\mathbb{C}\).
  </p>

</section>

</div>

## Density of Rational and Irrational Numbers

<!-- MATH1115-DENSITY-MODERNIZED -->

<section class="definition"
style="border:1px solid rgba(128,128,128,.25);border-radius:12px;padding:1rem 1.15rem;margin:1.25rem 0;">

  <div style="display:flex;align-items:center;gap:.65rem;margin-bottom:1rem;flex-wrap:wrap;">
    <span style="border:1px solid rgba(128,128,128,.3);border-radius:20px;padding:.2rem .65rem;font-size:.8rem;">Definition</span>
    <strong>Dense subset of the real numbers</strong>
  </div>

  <p>
    A set \(S\subseteq\mathbb{R}\) is
    <em>dense in</em> \(\mathbb{R}\) if every
    nonempty open interval contains an element of \(S\).
  </p>

  <p>
    Equivalently, for any real numbers \(a<b\),
    there exists \(s\in S\) such that
  </p>

  <div style="background:rgba(128,128,128,.06);border-radius:8px;padding:1rem;margin:1rem 0;">
  \[
  a<s<b.
  \]
  </div>

  <p style="font-size:.85rem;opacity:.7;">
    Not tested — included for understanding.
  </p>

</section>

<section class="remark"
style="border:1px solid rgba(128,128,128,.25);border-radius:12px;padding:1rem 1.15rem;margin:1.25rem 0;">

  <div style="display:flex;align-items:center;gap:.65rem;margin-bottom:1rem;flex-wrap:wrap;">
    <span style="border:1px solid rgba(128,128,128,.3);border-radius:20px;padding:.2rem .65rem;font-size:.8rem;">Remark</span>
    <strong>Density of rational and irrational numbers</strong>
  </div>

  <p>
    Both the rational numbers \(\mathbb{Q}\) and
    the irrational numbers
    \(\mathbb{R}\setminus\mathbb{Q}\)
    are dense in \(\mathbb{R}\).
  </p>

  <p>
    Therefore, between any two distinct real numbers
    there exists at least one rational number and
    at least one irrational number.
  </p>

  <p>
    Although the rational numbers form a countable set,
    they are distributed densely throughout the
    real number line.
  </p>

</section>

<section class="example"
style="border:1px solid rgba(128,128,128,.25);border-radius:12px;padding:1rem 1.15rem;margin:1.25rem 0;">

  <div style="display:flex;align-items:center;gap:.65rem;margin-bottom:1rem;flex-wrap:wrap;">
    <span style="border:1px solid rgba(128,128,128,.3);border-radius:20px;padding:.2rem .65rem;font-size:.8rem;">Example</span>
    <strong>Numbers between two real numbers</strong>
  </div>

  <p>
    The following examples illustrate how rational
    and irrational numbers can lie between two
    given real numbers.
  </p>

  <p><strong>(a)</strong> Between \(1.2\) and \(1.3\),
  the rational number \(1.25\) satisfies</p>

  \[
  1.2<1.25<1.3.
  \]

  <p><strong>(b)</strong> Between \(-2\) and \(-1.5\),
  the rational number \(-1.75\) satisfies</p>

  \[
  -2<-1.75<-1.5.
  \]

  <p><strong>(c)</strong> Between \(1\) and \(2\),
  the irrational number \(\sqrt{2}\) satisfies</p>

  \[
  1<\sqrt{2}<2.
  \]

  <p>
    These examples illustrate the density of rational
    and irrational numbers in the real numbers.
  </p>

</section>

## Decimal Representations

<!-- MATH1115-DECIMALS-MODERNIZED -->

<section class="definition"
style="border:1px solid rgba(128,128,128,.25);border-radius:12px;padding:1rem 1.15rem;margin:1.25rem 0;">

  <div style="display:flex;align-items:center;gap:.65rem;margin-bottom:1rem;flex-wrap:wrap;">
    <span style="border:1px solid rgba(128,128,128,.3);border-radius:20px;padding:.2rem .65rem;font-size:.8rem;">Definition</span>
    <strong>Decimal expansions</strong>
  </div>

  <p>
    Every real number has a decimal expansion.
    Its form helps us distinguish rational numbers
    from irrational numbers.
  </p>

  <p>
    A real number is <em>rational</em> if and only if
    its decimal expansion terminates or eventually repeats.
  </p>

  <p>
    An <em>irrational</em> number has a decimal expansion
    that neither terminates nor eventually repeats.
  </p>

</section>

<section class="example"
style="border:1px solid rgba(128,128,128,.25);border-radius:12px;padding:1rem 1.15rem;margin:1.25rem 0;">

  <div style="display:flex;align-items:center;gap:.65rem;margin-bottom:1rem;flex-wrap:wrap;">
    <span style="border:1px solid rgba(128,128,128,.3);border-radius:20px;padding:.2rem .65rem;font-size:.8rem;">Example</span>
    <strong>Types of decimal expansions</strong>
  </div>

  <p><strong>(a) Terminating decimal</strong></p>

  <div style="background:rgba(128,128,128,.06);border-radius:8px;padding:.75rem;margin:.75rem 0;">
  \[
  \frac{3}{8}=0.375
  \]
  </div>

  <p>
    This decimal terminates after three decimal places.
    Therefore, it represents a rational number.
  </p>

  <hr style="border:0;border-top:1px solid rgba(128,128,128,.2);margin:1.25rem 0;">

  <p><strong>(b) Repeating decimal</strong></p>

  <div style="background:rgba(128,128,128,.06);border-radius:8px;padding:.75rem;margin:.75rem 0;">
  \[
  \frac{2}{3}=0.\overline{6}=0.666\ldots
  \]
  </div>

  <p>
    The bar above \(6\) indicates that the digit
    repeats indefinitely. Hence, this is also
    a rational number.
  </p>

  <hr style="border:0;border-top:1px solid rgba(128,128,128,.2);margin:1.25rem 0;">

  <p>
    <strong>(c) Non-terminating, non-repeating decimal</strong>
  </p>

  <div style="background:rgba(128,128,128,.06);border-radius:8px;padding:.75rem;margin:.75rem 0;">
  \[
  \pi=3.1415926535\ldots
  \]
  </div>

  <p>
    The digits continue indefinitely without an
    eventually repeating pattern. Therefore,
    \(\pi\) is irrational.
  </p>

</section>

## Classification Exercise

<!-- MATH1115-CLASSIFICATION-MODERNIZED -->

<section class="exercise"
style="border:1px solid rgba(128,128,128,.25);border-radius:12px;padding:1rem 1.15rem;margin:1.25rem 0;">

  <div style="display:flex;align-items:center;gap:.65rem;margin-bottom:1rem;flex-wrap:wrap;">
    <span style="border:1px solid rgba(128,128,128,.3);border-radius:20px;padding:.2rem .65rem;font-size:.8rem;">
      Exercise
    </span>
    <strong>Classifying numbers</strong>
  </div>

  <p>
    For each number below, identify the smallest number
    system to which it belongs. Then list all the
    number systems containing it.
  </p>

  <ol type="a" style="padding-left:1.8rem;line-height:2.1;">
    <li>\(18\)</li>
    <li>\(-\sqrt{144}\)</li>
    <li>\(3i\)</li>
    <li>\(-\dfrac{7}{8}\)</li>
    <li>\(-137\)</li>
  </ol>

</section>

<section class="solution"
style="border:1px solid rgba(128,128,128,.25);border-radius:12px;padding:1rem 1.15rem;margin:1.25rem 0;">

  <div style="display:flex;align-items:center;gap:.65rem;margin-bottom:1rem;flex-wrap:wrap;">
    <span style="border:1px solid rgba(128,128,128,.3);border-radius:20px;padding:.2rem .65rem;font-size:.8rem;">
      Solution
    </span>
    <strong>Classification of the numbers</strong>
  </div>

  <p>
    The smallest number system containing each number,
    together with all applicable number systems, is
    given below.
  </p>

  <div style="overflow-x:auto;margin:1rem 0;">

    <table style="width:100%;min-width:580px;border-collapse:collapse;text-align:left;">

      <thead>
        <tr style="background:rgba(128,128,128,.07);">
          <th style="border:1px solid rgba(128,128,128,.25);padding:.8rem;">
            Number
          </th>
          <th style="border:1px solid rgba(128,128,128,.25);padding:.8rem;">
            Smallest set
          </th>
          <th style="border:1px solid rgba(128,128,128,.25);padding:.8rem;">
            All applicable sets
          </th>
        </tr>
      </thead>

      <tbody>

        <tr>
          <td style="border:1px solid rgba(128,128,128,.25);padding:.8rem;">
            \(18\)
          </td>
          <td style="border:1px solid rgba(128,128,128,.25);padding:.8rem;">
            \(\mathbb{N}\)
          </td>
          <td style="border:1px solid rgba(128,128,128,.25);padding:.8rem;">
            \(\mathbb{N},\mathbb{Z},\mathbb{Q},\mathbb{R},\mathbb{C}\)
          </td>
        </tr>

        <tr>
          <td style="border:1px solid rgba(128,128,128,.25);padding:.8rem;">
            \(-\sqrt{144}\)
          </td>
          <td style="border:1px solid rgba(128,128,128,.25);padding:.8rem;">
            \(\mathbb{Z}\)
          </td>
          <td style="border:1px solid rgba(128,128,128,.25);padding:.8rem;">
            \(\mathbb{Z},\mathbb{Q},\mathbb{R},\mathbb{C}\)
          </td>
        </tr>

        <tr>
          <td style="border:1px solid rgba(128,128,128,.25);padding:.8rem;">
            \(3i\)
          </td>
          <td style="border:1px solid rgba(128,128,128,.25);padding:.8rem;">
            \(\mathbb{C}\)
          </td>
          <td style="border:1px solid rgba(128,128,128,.25);padding:.8rem;">
            \(\mathbb{C}\)
          </td>
        </tr>

        <tr>
          <td style="border:1px solid rgba(128,128,128,.25);padding:.8rem;">
            \(-\dfrac{7}{8}\)
          </td>
          <td style="border:1px solid rgba(128,128,128,.25);padding:.8rem;">
            \(\mathbb{Q}\)
          </td>
          <td style="border:1px solid rgba(128,128,128,.25);padding:.8rem;">
            \(\mathbb{Q},\mathbb{R},\mathbb{C}\)
          </td>
        </tr>

        <tr>
          <td style="border:1px solid rgba(128,128,128,.25);padding:.8rem;">
            \(-137\)
          </td>
          <td style="border:1px solid rgba(128,128,128,.25);padding:.8rem;">
            \(\mathbb{Z}\)
          </td>
          <td style="border:1px solid rgba(128,128,128,.25);padding:.8rem;">
            \(\mathbb{Z},\mathbb{Q},\mathbb{R},\mathbb{C}\)
          </td>
        </tr>

      </tbody>

    </table>

  </div>

  <p>
    Recall that
    \(\mathbb{N}\subsetneq\mathbb{Z}\subsetneq
    \mathbb{Q}\subsetneq\mathbb{R}\subsetneq\mathbb{C}\).
  </p>

</section>

<section class="remark"
style="border:1px solid rgba(128,128,128,.25);border-radius:12px;padding:1rem 1.15rem;margin:1.25rem 0;">

  <div style="display:flex;align-items:center;gap:.65rem;margin-bottom:1rem;flex-wrap:wrap;">
    <span style="border:1px solid rgba(128,128,128,.3);border-radius:20px;padding:.2rem .65rem;font-size:.8rem;">
      Remark
    </span>
    <strong>Two useful observations</strong>
  </div>

  <p>
    Since \(-\sqrt{144}=-12\), it is an integer,
    not an irrational number.
  </p>

  <p>
    The number \(3i\) is purely imaginary.
    Although its real part is zero, its imaginary
    part is nonzero. Thus,
    \(3i\in\mathbb{C}\setminus\mathbb{R}\).
  </p>

</section>




