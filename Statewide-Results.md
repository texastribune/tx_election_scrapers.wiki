Here's an example of the scraper output of the Secretary of State's HTML looks like for one race, the real-time results of the 2014 Texas General Election for US Senate. You can recreate it yourself if you run the example bash commands inside the repo. If you run it from the command-line, the output is JSON. If you run it as a Python module, the output is Python.

## HTML example

https://github.com/texastribune/tx_election_scrapers/blob/master/tx_elections_scrapers/sos/support/rs-2012_rep_primary.htm

<table>
<tbody><tr><th width="40">RACE</th><th width="40" align="left">NAME</th><th width="160"></th><th width="60" align="left">PARTY</th><th width="100">EARLY VOTES</th><th width="60">PERCENT</th><th width="100">TOTAL VOTES</th><th width="40">PERCENT</th></tr><tr><td colspan="3"><a href="nov04_175_race0.htm">U. S. Senator</a></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td colspan="2">John Cornyn - Incumbent</td><td align="left">REP</td><td align="right">1,537,396</td><td align="right">61.16%</td><td align="right">2,855,068</td><td align="right">61.55%</td></tr><tr><td></td><td colspan="2">David M. Alameel</td><td align="left">DEM</td><td align="right">889,618</td><td align="right">35.39%</td><td align="right">1,594,252</td><td align="right">34.36%</td></tr><tr><td></td><td colspan="2">Rebecca Paddock</td><td align="left">LIB</td><td align="right">60,971</td><td align="right">2.42%</td><td align="right">133,467</td><td align="right">2.87%</td></tr><tr><td></td><td colspan="2">Emily "Spicybrown" Sanchez</td><td align="left">GRN</td><td align="right">24,794</td><td align="right">0.98%</td><td align="right">54,587</td><td align="right">1.17%</td></tr><tr><td></td><td colspan="2">Mohammed Tahiro</td><td align="left">W-I</td><td align="right">621</td><td align="right">0.02%</td><td align="right">1,178</td><td align="right">0.02%</td></tr><tr><td></td><td></td><td></td><td></td><td align="right">-----------</td><td></td><td align="right">-----------</td><td></td></tr><tr><td></td><td></td><td>Race Total</td><td></td><td align="right">2,513,400</td><td></td><td align="right">4,638,552</td><td></td></tr><tr><td></td><td></td><td>Early Provisional Ballots Reported</td><td></td><td align="right">3,703</td><td></td><td align="right"></td><td></td></tr><tr><td></td><td></td><td>Total Provisional Ballots Reported</td><td></td><td align="right"></td><td></td><td align="right">16,514</td><td></td></tr><tr><td></td><td></td><td>Precincts Reported</td><td></td><td align="right">8,453</td><td>of</td><td align="left">8,453 Precincts</td><td></td><td>100.00%</td></tr><tr><td></td><td></td><td>Statewide Turnout</td><td></td><td align="right">33.07%</td><td></td><td colspan="2" align="left">14,025,441 Registered Voters</td></tr><tr><td colspan="5">----------------------------------------</td><td></td><td></td><td></td><td></td></tr></tbody>
</table>

## Extracting data from the HTML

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
    }
  ],
  "type": "realtime", 
  "election": "2014 General Election", 
  "updated_at": "Unofficial Elections Results As Of:\u00a011/10/2014  5:07:56 PM"
}
```

## Structuring the data

```bash
$ cat support/rs-2014_general.htm | serialize_statewide | interpret_statewide --indent=2
```

```json
{
  "rows": [
    {
      "slug": "us-senator", 
      "data": [
        {
          "votes": 2855068, 
          "name": "John Cornyn", 
          "votes_early": 1537396, 
          "percent": "61.55%", 
          "percent_early": "61.16%", 
          "incumbent": true, 
          "party": "REP", 
          "slug": "john-cornyn"
        }, 
        {
          "votes": 1594252, 
          "name": "David M. Alameel", 
          "votes_early": 889618, 
          "percent": "34.36%", 
          "percent_early": "35.39%", 
          "incumbent": false, 
          "party": "DEM", 
          "slug": "david-m-alameel"
        }, 
        {
          "votes": 133467, 
          "name": "Rebecca Paddock", 
          "votes_early": 60971, 
          "percent": "2.87%", 
          "percent_early": "2.42%", 
          "incumbent": false, 
          "party": "LIB", 
          "slug": "rebecca-paddock"
        }, 
        {
          "votes": 54587, 
          "name": "Emily \"Spicybrown\" Sanchez", 
          "votes_early": 24794, 
          "percent": "1.17%", 
          "percent_early": "0.98%", 
          "incumbent": false, 
          "party": "GRN", 
          "slug": "emily-spicybrown-sanchez"
        }, 
        {
          "votes": 1178, 
          "name": "Mohammed Tahiro", 
          "votes_early": 621, 
          "percent": "0.02%", 
          "percent_early": "0.02%", 
          "incumbent": false, 
          "party": "W-I", 
          "slug": "mohammed-tahiro"
        }
      ], 
      "name": "U. S. Senator", 
      "metadata": {
        "precincts_total": 8453, 
        "votes": 4638552, 
        "provisional_early": 16514, 
        "statewide_turnout_percent": "33.07%", 
        "registered_coters": 14025441, 
        "precincts_reported": 8453, 
        "votes_early": 2513400, 
        "provisional": 3703, 
        "precincts_reported_percent": "100.00%"
      }
    }
  ], 
  "total_rows": 160, 
  "updated_at": "2014-11-10T17:07:56", 
  "election": "2014 General Election", 
  "party": null, 
  "type": "realtime", 
  "slug": "2014-general-election"
}
```