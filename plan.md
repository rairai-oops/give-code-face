START  
Input balance  
Input transfer amount  
IF balance \<= 0  
	Output "No money in your account”  
ELSE IF transfer \<= 0 OR transfer \> balance  
	Output “This amount cannot be transferred”  
ELSE  
IF transfer \< 500  
	fee=0  
ELSE IF transfer \<= 1000  
	fee= transfer\* 0.01  
ELSE  
	fee \= transfer\* 0.02  
total= transfer+ fee  
IF total \> balance  
	Output “Your balance cannot cover this fee”  
ELSE  
	Output transfer, fee, total  
END  
