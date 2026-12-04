---
layout: quote
---

# Quick Reference: Looping through sequences

<table>
  <thead>
    <tr><th>Concept</th><th>Example</th></tr>
  </thead>
  <tbody>
    <tr v-click><td>Loop through list</td><td><code>for item in items:</code></td></tr>
    <tr v-click><td>Loop through string</td><td><code>for char in name:</code></td></tr>
    <tr v-click><td>Loop with index</td><td><code>for i in range(len(items)):</code></td></tr>
    <tr v-click><td>Build new list</td><td><code>new = []</code> then <code>new.append(item)</code></td></tr>
    <tr v-click><td>Sum a list</td><td><code>total = 0</code> then <code>total += item</code></td></tr>
    <tr v-click><td>Min / max / sum</td><td><code>min(items)</code>, <code>max(items)</code>, <code>sum(items)</code></td></tr>
  </tbody>
</table>


---
layout: quote
---

# Quick Reference: List comprehensions

<table>
  <thead>
    <tr><th>Concept</th><th>Example</th></tr>
  </thead>
  <tbody>
    <tr v-click><td>Transform each item</td><td><code>[x * 2 for x in items]</code></td></tr>
    <tr v-click><td>Filter items</td><td><code>[x for x in items if x &gt; 0]</code></td></tr>
    <tr v-click><td>Transform + filter</td><td><code>[x.upper() for x in words if len(x) &gt; 3]</code></td></tr>
    <tr v-click><td>From range</td><td><code>[n ** 2 for n in range(1, 11)]</code></td></tr>
  </tbody>
</table>


---
layout: quote
---

# Quick Reference: range()

<table>
  <thead>
    <tr><th>Concept</th><th>Example</th></tr>
  </thead>
  <tbody>
    <tr v-click><td>Count 0 to 4</td><td><code>for i in range(5):</code></td></tr>
    <tr v-click><td>Count 1 to 5</td><td><code>for i in range(1, 6):</code></td></tr>
    <tr v-click><td>Count with step</td><td><code>for i in range(0, 10, 2):</code></td></tr>
    <tr v-click><td>Countdown</td><td><code>for i in range(5, 0, -1):</code></td></tr>
  </tbody>
</table>
