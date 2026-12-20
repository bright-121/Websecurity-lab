# **Lab1: SQL injection vulnerability in WHERE clause allowing retrieval of hidden data**

\=\> I modified the category parameter, giving it the value '+OR+1=1--   
\=\> The quote(‘) closes the opened quotes, which takes something from the user 

\=\> as we know when we use  “OR” if one the statement is true the the two condition is true so it will print out all the products 

\=\>Given

SELECT \* FROM products WHERE category \= 'Gifts' AND released \= 1