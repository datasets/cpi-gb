<a className="gh-badge" href="https://datahub.io/core/cpi-gb"><img src="https://badgen.net/badge/icon/View%20on%20datahub.io/orange?icon=https://datahub.io/datahub-cube-badge-icon.svg&label&scale=1.25" alt="badge" /></a>

UK prices fell over the 19th century, then rose about 170-fold after 1900: what cost £1 in 1900 cost about £170 in 2025. The data is the long-run Retail Prices Index (RPI) and its annual inflation rate from 1800, with the index monthly since 1947, from the Office for National Statistics. RPI usually runs higher than the official CPI measure: 11.6% against 9.1% in 2022.

## Data

Both source series are the Office for National Statistics' long-run Retail Prices Index (RPI), not the Consumer Prices Index (CPI) that the UK now uses for its official inflation rate. RPI usually shows higher inflation.

* [Price index, 1800 to present](https://www.ons.gov.uk/economy/inflationandpriceindices/timeseries/cdko/mm23) (series CDKO, January 1974 = 100)
* [Annual inflation, 1800 to present](https://www.ons.gov.uk/economy/inflationandpriceindices/timeseries/cdsi/mm23) (series CDSI)

The script splits the yearly index from the monthly one and tidies the dates.

### Processing

    pip install -r scripts/requirements.txt
    python scripts/process.py
