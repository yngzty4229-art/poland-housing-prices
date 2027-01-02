# Poland housing prices – official notarial deed data, updated weekly

What apartments **really sell for** in Poland's largest cities: the median price per m² from notarial deeds in the official Real Estate Price Register (*Rejestr Cen Nieruchomości*, RCN), compared with developers' asking prices from the price lists they must publish daily on dane.gov.pl. An automated pipeline refreshes this repository every week.

In January 2027, the median apartment sold in **Warsaw** went for **16,273 PLN per m²**, in **Czestochowa** for **6,903 PLN** – according to notarial deeds, not listings.

![Map: median apartment price per m² in notarial deeds](maps/prices.png)

## Latest numbers (2027-01-02)

| City | Median deed price (PLN/m²) | Year on year | New-build deeds | Resale deeds | Developers' asking price | Asking vs new-build deeds | Deeds up to |
|---|---:|---:|---:|---:|---:|---:|---|
| Warsaw | 16,273 | +6.2% | 16,096 | 16,504 | 17,250 | +7.2% | August 2026 |
| Krakow | 15,066 | +3.6% | 15,201 | 14,894 | 15,887 | +4.5% | December 2026 |
| Wroclaw | 12,820 | +2.5% | 12,956 | 12,661 | 15,400 | +18.9% | September 2026 |
| Gdansk | 12,621 | +6.3% | 11,911 | 13,119 | 14,260 | +19.7% | January 2026 |
| Gdynia | 11,956 | +2.8% | 12,363 | 11,707 | 13,300 | +7.6% | June 2026 |
| Poznan | 11,725 | +4.6% | 11,982 | 11,498 | 13,428 | +12.1% | November 2026 |
| Szczecin | 10,427 | +5.0% | 11,112 | 9,747 | 12,300 | +10.7% | November 2026 |
| Lublin | 10,191 | +1.4% | 8,849 | 10,191 | 11,388 | – | November 2026 |
| Kielce | 10,055 | +9.8% | 11,109 | 8,726 | 11,200 | +0.8% | November 2026 |
| Bialystok | 10,008 | +4.8% | 10,179 | 9,821 | 11,302 | +11.0% | November 2026 |
| Katowice | 9,927 | +0.6% | 11,165 | 8,174 | 12,776 | +14.4% | November 2026 |
| Rzeszow | 9,921 | +0.8% | 9,577 | 10,366 | 11,100 | +15.9% | December 2026 |
| Torun | 9,789 | +7.4% | 10,244 | 9,172 | 12,300 | +20.1% | November 2026 |
| Olsztyn | 9,349 | +8.1% | 9,575 | 9,129 | 11,100 | +15.9% | August 2026 |
| Lodz | 9,233 | – | 10,060 | 7,800 | 11,489 | +14.2% | November 2026 |
| Bydgoszcz | 8,846 | +7.4% | 9,934 | 8,117 | 10,900 | +9.7% | October 2026 |
| Czestochowa | 6,903 | −3.9% | 8,267 | 6,117 | 8,300 | +0.4% | December 2026 |

![Map: developers' asking prices vs new-build deeds](maps/gap.png)

## Data files

- [`data/cities.csv`](data/cities.csv) – the latest table (median, quartiles, primary vs resale, year on year, developers' asking prices and the gap)
- [`data/history/`](data/history) – a snapshot every week, so the time series grows over time

## Data for a specific address

The same official sources, for any address in Poland, through ready-made APIs (Apify Actors – also usable without code, with Excel/CSV export):

- [Transaction prices from notarial deeds](https://apify.com/kris_fili/poland-real-estate-transaction-prices) – median, quartiles, trend and the list of deeds around any address
- [Apartment valuation (AVM)](https://apify.com/kris_fili/poland-apartment-valuation) – an estimated value for any apartment from comparable deeds
- [New-build prices](https://apify.com/kris_fili/poland-new-build-apartment-prices) – every developer offer around an address
- [Asking vs transaction price gap](https://apify.com/kris_fili/poland-housing-price-gap) – both sources compared for any location

## Use it from an AI assistant (MCP)

Add this remote MCP server to Claude, ChatGPT, Cursor or any other MCP client – it gives the assistant the four tools above (on first use you sign in with an Apify account, free tier available):

```json
{
  "mcpServers": {
    "poland-housing": {
      "url": "https://mcp.apify.com?tools=kris_fili/poland-apartment-valuation,kris_fili/poland-real-estate-transaction-prices,kris_fili/poland-new-build-apartment-prices,kris_fili/poland-housing-price-gap"
    }
  }
}
```

Then ask, for example: *"How much is a 54 m² two-room flat at Długa 12 in Kraków worth? Use notarial deed prices."*

Prefer a local server (stdio, `uvx`)? See [poland-housing-mcp](https://github.com/yngzty4229-art/poland-housing-mcp).

## Methodology

- **Deeds:** apartment sales from the RCN register (GUGiK bulk export + live web service), market sales of full ownership only, implausible prices and outliers removed.
- **12-month window** ending at the latest deed published for each city – counties publish with different delays (see the last column).
- **Year on year:** median of the last 12 months vs the 12 months before, shown only when both periods have comparable coverage.
- **Asking prices:** available apartments in developers' official daily price lists, whole city.
- New-build deeds are often signed at handover, so they reflect older price lists – part of the gap is timing.

## Sources and license

Source data: Rejestr Cen Nieruchomości – Główny Urząd Geodezji i Kartografii (public register, free since 13 Feb 2026); developers' price lists – dane.gov.pl. Voivodeship borders: PRG (GUGiK). The tables and maps in this repository are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) – please credit "Poland housing prices, github.com/yngzty4229-art/poland-housing-prices".

---

### Po polsku

**Ceny transakcyjne mieszkań w największych miastach Polski – z aktów notarialnych, aktualizowane co tydzień.** Mediana ceny za m² z Rejestru Cen Nieruchomości (RCN) w 17 miastach, rynek pierwotny i wtórny, zmiana rok do roku oraz ceny ofertowe z cenników deweloperów (dane.gov.pl) i różnica między nimi. Dane w pliku [`data/cities.csv`](data/cities.csv), co tydzień nowy zrzut w [`data/history/`](data/history). Dane dla konkretnego adresu i wycena mieszkania: [apify.com/kris_fili](https://apify.com/kris_fili).
