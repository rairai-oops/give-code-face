Raihana Saha Musah  
Cohort D  
Brief- Takes a transfer amount, applies fee bands you define (for example,  
higher fees above GH₵1,000), and shows the fee and total. Rejects zero  
or negative amounts.

[https\://python-web-app-port-4lq9.bolt.host](https://python-web-app-port-4lq9.bolt.host)

| Test | Transfer | Python output | App output |
| ----- | ----- | ----- | ----- |
| Normal, free band | 300 | Fee 0.00, total 300.00 | Fee 0.00, total 300.00 |
| Boundary | 500 | Fee 5.00, total 505.00 | Fee 5.00, total 505.00 |
| Boundary | 1000 | Fee 10.00, total 1010.00 | Fee 10.00, total 1010.00 |
| Normal, top band | 1200 | Fee 24.00, total 1224.00 | Fee 24.00, total 1224.00 |
| Bad input | \-5 | This amount cannot be transferred. | This amount cannot be transferred. |

REFLECTION

1. The calculations, the fee bands and the checks for zero, negative and too-large amounts all carried over, with the same boundaries. input() became form fields and print() became text on the page.  
2. The app never gave a different answer from my Python. I ran the same five tests in both and the results matched.  
3. The app added my comments to the display so the user can understand what happens for the fee to be calculated. A red box around error messages, and styling on the inputs and a green logo icon at the top.  
4. Anyone sending small amounts could use it.