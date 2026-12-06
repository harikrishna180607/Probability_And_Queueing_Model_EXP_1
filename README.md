# Probability_And_Queueing_Model_EXP_1
# Date: 21/10/2026
# Name: Harikrishna
# Register Number: 212225240046
# EXP:1 Mean and variance of a discrete distribution

# Aim
    To find mean and variance of arrival of objects from the feeder using probability distribution
# Software Required:
    Python and Visual components tool
# Theory:

  The expectation or the mean of a discrete random variable is a weighted average of all possible
values of the random variable. The weights are the probabilities associated with the corresponding values. It is calculated as,


<img width="300" height="155" alt="image" src="https://github.com/user-attachments/assets/44736cb0-ced2-4021-aa8f-61a44d43b7cd" />

  The variance of a random variable shows the variability or the scatterings of the random
variables. It shows the distance of a random variable from its mean. It is calculated as


<img width="479" height="101" alt="image" src="https://github.com/user-attachments/assets/09e087a1-e529-4dbe-866f-c390deff0fd9" />


# Procedure :
  1. Construct frequency distribution for the data
  2. Find the probability distribution from frequency distribution.
  3. Calculate mean using

<img width="270" height="62" alt="image" src="https://github.com/user-attachments/assets/ca9bb92e-81d1-4182-a4a2-d2326ea365c2" />

4. Find

<img width="209" height="61" alt="image" src="https://github.com/user-attachments/assets/9293c8c4-66c6-4445-9055-6184cbffdad0" />

5. Calculate variance using

   <img width="189" height="44" alt="image" src="https://github.com/user-attachments/assets/2fa0a521-6b9d-41e5-9db6-afd0515b03b3" />

# Program:

```
import numpy as np
L=[int(i) for i in input().split()]
N=len(L); M=max(L)
x=list();f=list()
for i in range (M+1):
 c = 0
 for j in range(N):
 if L[j]==i:
 c=c+1
 f.append(c)
 x.append(i)
sf=np.sum(f)
p=list()
for i in range(M+1):
 p.append(f[i]/sf)
mean=np.inner(x,p)
EX2=np.inner(np.square(x),p)
var=EX2-mean**2
SD=np.sqrt(var)
print("The Mean arrival rate is %.3f "%mean)
print("The Variance of arrival from feeder is %.3f "%var)
print("The Standard deviation of arrival from feeder is %.3F "%SD)



```
# Output:

   <img width="554" height="227" alt="image" src="https://github.com/user-attachments/assets/e74a8e0b-813f-49e0-a0f2-94b980a9415f" />
   
# Result:
  The mean and variance of arrivals of objects from feeder using probability
distribution are calculated

