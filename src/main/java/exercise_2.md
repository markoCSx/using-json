Question 1: Year company was founded </br>
```JSON
{
  "company": "SpringBootAppBuilders",
  "founded": 2019,
```
Question 2: How many departments does the company have </br>
Question 3: On which floor does IT department reside
```JSON
{ 1
"name": "HR",
"floor": 1,
"employees":
{ 2
"name": "IT", 
"floor": 3, 
"employees":
{ 3
"name": "Sales",
"floor": 2,
"employees":
```
Question 4: How many employees work in Sales
```JSON
{
"name": "Sales",
"employees":
{
"name": "Patrick Star",
{
"name": "Mr. Krabs",
{
"name": "Pearl Krabs",
```
Question 5: What is SpongeBob's third hobby
```JSON
{
"name": "SpongeBob SquarePants",
"hobbies": ["jellyfishing", "karate", --> "bubble blowing" <-- , "cooking"],
```
Question 6: Who lives at 122 Conch Street
```JSON
{
"name": "Squidward Tentacles",
"street": "122 Conch Street",
```
Question 7: What is Karen Plankton's job title
```JSON
{
"name": "Karen Plankton",
"jobTitle": "Database Administrator"
```
Question 8: Which employees are not full-time
```JSON
"name": "Gary the Snail",
"fullTime": false,

"name": "Pearl Krabs",
"fullTime": false
```
Question 9: Who shares the same address 
            Why might that be - They live together
```JSON
"name": "SpongeBob SquarePants",
"address": {
  "street": "124 Conch Street"
},
"name": "Gary the Snail",
"address": {
  "street": "124 Conch Street",
  "city": "Bikini B,,
}
{
"name": "Mr. Krabs",
"address": {
  "street": "3541 Anchor Way",
{
"name": "Pearl Krabs",
"address": {
  "street": "3541 Anchor Way",
```
Question 10: What is Patrick Star's second interest
```JSON
{
"name": "Patrick Star",
"interests": ["rocks", --> "doing nothing professionally" <--]
```
Question 11: How many hobbies does Sandy Cheeks have
```JSON
{
"name": "Sandy Cheeks",
"hobbies": [1 "karate", 2 "science experiments", 3 "surfing", 4 "rodeo"],
```
Question 12: What is the zip code of the employee who plays clarinet
```JSON
{
"name": "Squidward Tentacles",
  "address": {
    "zipCode": --> "BB-1003" <--
"hobbies": ["playing the clarinet"]
```
Question 13: Who is the youngest employee across all departments
```JSON
ages [34, 28, 36, 45, 38, 32, 35, 57, 23]
{
"name": "Pearl Krabs",
"age": 23,
```
Question 14: Which department has the most employees
```JSON
departments": [
{
"name": "HR",
"employees": [2]
}
{
  "name": "IT",
  "floor": 3,
  "employees": [4] <--
}
{
  "name": "Sales",
  "floor": 2,
  "employees": [3]
}
```
Question 15: What type is the value of active at the top level E.g. is it a string, a number, or something else
```JSON
{
"company": "SpringBootAppBuilders",
"founded": 2019,
"active": true <-- boolean
```