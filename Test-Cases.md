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
<td>TF 5</td>
<td>B3. Highscoresystem</td>
<td>hämta highscore listan</td>
<td>Starta upp webbapplikationen, om värderna i databasen renderas ut sorterade i en table så ses testet som lyckat.</td>

</tr>
<tr>
<td>TF 6</td>
<td>B3. Highscoresystem</td>
<td>Skicka highscores</td>
<td>Spela en runda av spelet. Testar att spara poäng till databasen, om det lagras så anses testet lyckat </td>

</tr>