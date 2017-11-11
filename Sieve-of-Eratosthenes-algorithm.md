<pre>
 <b>Input</b>: an integer <i>n</i> &gt; 1.
 
 <b>Let</b> <i>A</i> be an <b>array of Boolean</b> values, indexed by <b>integer</b>s 2 to <i>n</i>,
 initially all <b>set</b> to <b>true</b>.
 
 <b>for</b> <i>i</i> = 2, 3, 4, ..., not exceeding <span class="texhtml"><i><span class="nowrap">√<span style="border-top:1px solid; padding:0 0.1em;">n</span></span></i></span>:
   <b>if</b> <i>A</i>[<i>i</i>] <b>is</b> <b>true</b>:
     <b>for</b> <i>j</i> = <i>i</i><sup>2</sup>, <i>i</i><sup>2</sup>+<i>i</i>, <i>i</i><sup>2</sup>+2<i>i</i>, <i>i</i><sup>2</sup>+3<i>i</i>, ..., not exceeding <i>n</i>:
       <i>A</i>[<i>j</i>] := <b>false</b>.
 
 <b>Output</b>: all <i>i</i> such that <i>A</i>[<i>i</i>] <b>is</b> <b>true</b>.
</pre>


The algorithm described above is meant for calculating all primes not greater than <i>n</i>, based on the Sieve of Eratosthenes method.