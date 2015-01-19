Example

https://github.com/texastribune/tx_election_scrapers/blob/master/tx_elections_scrapers/sos/support/rs-2012_rep_primary.htm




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