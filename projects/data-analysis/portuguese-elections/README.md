# Portuguese Elections in Data, 1975–2025

An interactive analysis of the 19 parliamentary elections held in Portugal since 1975, the first after the return to democracy.

**[View the project](https://azevedosilva-d.lovable.app/past-projects/portuguese-elections-data-analysis)**

## Why I built it

Portugal's election results are public, but they are spread across many separate tables, and party alliances change from one election to the next. That makes long-term trends hard to see. I wanted one consistent dataset, and a clear way to explore it.

## What I did

I compiled datasets from multiple sources, then used Claude to analyse and visualise them.

- **Combined the sources** into one dataset, and checked that the tables added up to their own totals.
- **Grouped alliances** with the party that led them, so results can be compared over time.
- **Found and documented errors in the source tables.** For example, one table for 2024 adds up to 185 seats instead of 230.
- **Built interactive charts**, including an election timeline and a map by constituency.

## What you can explore

- Turnout and abstention
- Votes and seats by party, and how closely the two match
- Results by constituency, from 1976
- How fragmented parliament has been
- The share of women in parliament
- Who led each list

## Data sources

- [PORDATA](https://www.pordata.pt/subtema/portugal/assembleia+da+republica-186): voters, ballots, votes and seats
- [Comissão Nacional de Eleições (CNE)](https://www.cne.pt): official results by constituency
- English Wikipedia: party leaders

## Tools

Python, React and Recharts, with code written by Claude. Published with Lovable.

[Back to data analysis projects](../README.md)
