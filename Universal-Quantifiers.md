Concrete/Primitive Types:  c  
Type Variables:            v  
Type Expressions:          t  
Types:                     T  
Free Variables of x:       FV (x)  
Universal Quantifiers:     forall v. T  
  
t = t -> t  
  | (t , t)  
  | v  
  | c ;  
  
T = forall v. T  
  | t ;  
  
===========  
FV (c) = {}  
  
============  
FV (v) = {v}  
  
       t = t1 -> t2  
==========================  
FV (t) = FV (t1) U FV (t2)  