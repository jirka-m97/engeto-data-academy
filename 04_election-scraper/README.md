# Election scraper

The third project of the ENGETO Online Python Academy. The script downloads the results
of the 2017 Czech parliamentary elections for one district from volby.cz and saves them
to a CSV file, one row per municipality. The original description in Czech is in
[README_cs.md](README_cs.md).

## How it works

1. It loads the district page and reads the list of municipalities: their codes, names
   and links to their detailed results.
2. It opens the page of each municipality and reads the number of registered voters,
   issued envelopes and valid votes.
3. From the two tables on the same page it reads the votes for each political party.
4. It writes everything into one CSV file. The party names become columns, so the file
   is ready for further analysis, for example in Excel or pandas.

## Installation

Create a virtual environment and install the libraries:

```
pip install -r requirements.txt
```

The script needs `requests` to download the pages and `beautifulsoup4` to read the HTML.

## Usage

The script takes two arguments: the link to a district on volby.cz and the name of the
output file. For example, for the Prostějov district:

```
python main.py "https://www.volby.cz/pls/ps2017nss/ps32?xjazyk=CZ&xkraj=12&xnumnuts=7103" "vysledky_voleb_prostejov.csv"
```

If an argument is missing, the script prints how to call it and stops. While running it
prints:

```
Stahuji data z webové stránky: https://www.volby.cz/pls/ps2017nss/ps32?xjazyk=CZ&xkraj=12&xnumnuts=7103.
Vyextrahovaná data ukládám do souboru: vysledky_voleb_prostejov.csv.
Ukončuji proces extrahování.
```

## Output

`vysledky_voleb_prostejov.csv` in this folder is a sample output for Prostějov
(97 municipalities). The first columns are:

| Column | Meaning |
|--------|---------|
| `code` | municipality code |
| `location` | municipality name |
| `registered` | registered voters |
| `envelopes` | issued envelopes |
| `valid` | valid votes |

They are followed by one column per political party with its number of votes:

```
code,location,registered,envelopes,valid,Občanská demokratická strana,...
506761,Alojzov,205,145,144,29,0,0,9,0,5,17,4,1,1,0,0,18,0,5,32,0,0,6,0,0,1,1,15,0
589268,Bedihošť,834,527,524,51,0,0,28,1,13,123,2,2,14,1,0,34,0,6,140,0,0,26,0,0,0,0,82,1
```
