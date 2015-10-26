## Test Case
<table>
<tr>
<th>Test Case</th>
<th>Requirement</th>
<th>Method</th>
<th>Expected</th>
<th>Result</th>


</tr>
<tr>
<td>TC 1</td>
<td>R1. If the user wins. He will type in a username, that username will be presented as a winner the for the day.  </td>
<td>Win the quiz, type in Filip Rydberg</td>
<td>The winner 2015-10-26 was Filip Rydberg</td>
<td>The winner 2015-10-26 was Filip Rydberg</td>
</tr>
<tr>
<td>TC 2</td>
<td>R2. Each user has 3 attempts per cookie.</td>
<td>Type in three wrong attempts</td>
<td>submit button will be greyed out, and text "You are out of attempts for today.<br> Come back tomorrow at 12:00!" will be printed out</td>
<td>submit button will be greyed out, and text "You are out of attempts for today.<br> Come back tomorrow at 12:00!" will be printed out</td>
</tr>
<tr>
<td>TC 3</td>
<td>R3. No Tag-input</td>
<td>Type in '<>>><footer> into the answerfield.</td>
<td>"Not a valid answer"</td>
<td>"Not a valid answert"</td>
</tr>
<td>TC 4</td>
<td>R4. A user is saved in a cookie until 12:00 next day.</td>
<td>Create a new user. Check "Cookie Expires in Inspect Element -> resources" at 2015-10-26</td>
<td>Cookie Expires 2015-10-27-11:00 GMT</td>
<td>Cookie Expires 2015-10-27-11:00 GMT</td>

</tr>
<tr>
<td>TC 5</td>
<td>R5 & R6 (Tips)</td>
<td>Change the time of the Tips, to suite my current time. Current time 04:17, tip 1 time: 04:00, tip 2 time: 06:00</td>
<td>Tip 1: Showed Tip 2:Not Showed</td>
<td>Tip 1: Showed Tip 2:Not Showed</td>

</tr>
<tr>
<td>TC 6</td>
<td>R7. If user types in an invalid answer, it will not count as a try.</td>
<td>Start the page, clean cookies. enter "<>" as answer. press submit, then enter 12345 as answer and press submit.</td>
<td>"2 tries left"</td>
<td>"2 tries left"</td>
</tr>

