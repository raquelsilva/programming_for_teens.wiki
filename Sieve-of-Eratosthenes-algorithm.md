Input: an integer n > 1.  
 </br>  
Let A be an array of Boolean values, indexed by integers 2 to n, initially all set to true.  
 </br>  

<ul>
  <li>for i = 2, 3, 4, ..., not exceeding √n: </li>    
    <ul>
      <li>if A[i] is true: </li>  
        <ul>
          <li>for j = i2, i2+i, i2+2i, i2+3i, ..., not exceeding n:</li>  
            <ul>
              <li>  A[j] := false. </li>  
     </ul>
     <ul>
      <li>Output: all i such that A[i] is true. </li>  
     </ul>

This algorithm produces all primes not greater than n. 