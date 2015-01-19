Example

https://github.com/texastribune/tx_election_scrapers/blob/master/tx_elections_scrapers/sos/support/rs-2012_rep_primary.htm

<table>
<tbody><tr><th width="40">RACE</th><th width="40" align="left">NAME</th><th width="160"></th><th width="60" align="left">PARTY</th><th width="100">EARLY VOTES</th><th width="60">PERCENT</th><th width="100">TOTAL VOTES</th><th width="40">PERCENT</th></tr><tr><td colspan="3"><a href="nov04_175_race0.htm">U. S. Senator</a></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td colspan="2">John Cornyn - Incumbent</td><td align="left">REP</td><td align="right">1,537,396</td><td align="right">61.16%</td><td align="right">2,855,068</td><td align="right">61.55%</td></tr><tr><td></td><td colspan="2">David M. Alameel</td><td align="left">DEM</td><td align="right">889,618</td><td align="right">35.39%</td><td align="right">1,594,252</td><td align="right">34.36%</td></tr><tr><td></td><td colspan="2">Rebecca Paddock</td><td align="left">LIB</td><td align="right">60,971</td><td align="right">2.42%</td><td align="right">133,467</td><td align="right">2.87%</td></tr><tr><td></td><td colspan="2">Emily "Spicybrown" Sanchez</td><td align="left">GRN</td><td align="right">24,794</td><td align="right">0.98%</td><td align="right">54,587</td><td align="right">1.17%</td></tr><tr><td></td><td colspan="2">Mohammed Tahiro</td><td align="left">W-I</td><td align="right">621</td><td align="right">0.02%</td><td align="right">1,178</td><td align="right">0.02%</td></tr><tr><td></td><td></td><td></td><td></td><td align="right">-----------</td><td></td><td align="right">-----------</td><td></td></tr><tr><td></td><td></td><td>Race Total</td><td></td><td align="right">2,513,400</td><td></td><td align="right">4,638,552</td><td></td></tr><tr><td></td><td></td><td>Early Provisional Ballots Reported</td><td></td><td align="right">3,703</td><td></td><td align="right"></td><td></td></tr><tr><td></td><td></td><td>Total Provisional Ballots Reported</td><td></td><td align="right"></td><td></td><td align="right">16,514</td><td></td></tr><tr><td></td><td></td><td>Precincts Reported</td><td></td><td align="right">8,453</td><td>of</td><td align="left">8,453 Precincts</td><td></td><td>100.00%</td></tr><tr><td></td><td></td><td>Statewide Turnout</td><td></td><td align="right">33.07%</td><td></td><td colspan="2" align="left">14,025,441 Registered Voters</td></tr><tr><td colspan="5">----------------------------------------</td><td></td><td></td><td></td><td></td></tr></tbody>
</table>


```bash
$ cat support/rs-2014_general.htm | serialize_statewide
```

```json
{
  "total_rows": 160, 
  "rows": [
    {
      "data": [
        [
          "John Cornyn - Incumbent", 
          "REP", 
          "1,537,396", 
          "61.16%", 
          "2,855,068", 
          "61.55%"
        ], 
        [
          "David M. Alameel", 
          "DEM", 
          "889,618", 
          "35.39%", 
          "1,594,252", 
          "34.36%"
        ], 
        [
          "Rebecca Paddock", 
          "LIB", 
          "60,971", 
          "2.42%", 
          "133,467", 
          "2.87%"
        ], 
        [
          "Emily \"Spicybrown\" Sanchez", 
          "GRN", 
          "24,794", 
          "0.98%", 
          "54,587", 
          "1.17%"
        ], 
        [
          "Mohammed Tahiro", 
          "W-I", 
          "621", 
          "0.02%", 
          "1,178", 
          "0.02%"
        ]
      ], 
      "name": "U. S. Senator", 
      "metadata": [
        [
          "Race Total", 
          "", 
          "2,513,400", 
          "", 
          "4,638,552", 
          ""
        ], 
        [
          "Early Provisional Ballots Reported", 
          "", 
          "3,703", 
          "", 
          "", 
          ""
        ], 
        [
          "Total Provisional Ballots Reported", 
          "", 
          "", 
          "", 
          "16,514", 
          ""
        ], 
        [
          "Precincts Reported", 
          "", 
          "8,453", 
          "of", 
          "8,453 Precincts", 
          "", 
          "100.00%"
        ], 
        [
          "Statewide Turnout", 
          "", 
          "33.07%", 
          "", 
          "14,025,441 Registered Voters"
        ]
      ]
    }, 
  ],
  "type": "realtime", 
  "election": "2014 General Election", 
  "updated_at": "Unofficial Elections Results As Of:\u00a011/10/2014  5:07:56 PM"
}
```