
![](https://github.com/raquelsilva/programming_for_teens/blob/master/images/erastosthenes_algorithm.jpg)

<div class="highlight"><pre><span></span><span class="n">Input: an integer n > 1.</span> </br> 
<span class="n">Let A be an array of Boolean values, indexed by integers 2 to n, initially all set to true.</span> </br> 
<span class="n">for i = 2, 3, 4, ..., not exceeding √n:</span>
      <span class="n">if A[i] is true:</span>
          <span class="n">for j = i2, i2+i, i2+2i, i2+3i, ..., not exceeding n:</span>
                 <span class="n">A[j] := false.</span>  </br> 
<span class="n">Output: all i such that A[i] is true.</span>
</pre></div>


This algorithm produces all primes not greater than n. 