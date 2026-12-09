# SplitEasy

A shared expense splitter for friends, hostel mates and roommates. Add people, log who paid for what, see who owes whom, and settle up with a small number of payments.

## Features
- Add people and log expenses with a description, amount (Rs), category, payer and the people sharing the cost
- Live balances showing who owes money and who gets money back
- Settle-up suggestions that match the largest debtor with the largest creditor to keep the number of payments low
- Spending-by-category bar chart with the total amount spent
- Export all expenses to a CSV file
- Demo data button to try the app instantly
- Data saved in your browser using localStorage

## How it works
All amounts are stored in paise (whole numbers), so there are no floating-point rounding errors. When a bill does not divide equally, the leftover paise are shared out one by one so the totals always add up exactly.

## Built with
HTML, CSS and JavaScript. No frameworks and no installation needed.

## How to run
Download `SplitEasy.html` and open it in any modern browser.

## Author
Chiranthan N G Bhat - [LinkedIn](https://www.linkedin.com/in/chiranthanngbhat/)
