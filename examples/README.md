# Examples

This directory contains a few usage examples for Uplink. If you notice a need for a particular example, 
feel free to [open an Issue](https://github.com/prkumar/uplink/issues/new). Or, to contribute your own example,
[open a Pull Request](https://github.com/prkumar/uplink/compare) -- please include a README detailing the example's
purpose and add a short description to the "Table of Contents" section below.

## Table of Contents

- **[async-requests](async-requests)**: Use [`aiohttp`](https://github.com/aio-libs/aiohttp) or 
  [`twisted`](https://github.com/twisted/twisted) for non-blocking I/O
- **[Custom CSV converter](#custom-csv-converter)**: Read CSV rows with a client-specific converter factory.
- **[github-api](github-api)**: Consume the GitHub API to serve a downstream HTTP service with Flask.
- **[handler_callbacks](handler_callbacks)**: Handle client errors and responses using callbacks.
- **[marshmallow](marshmallow)**: Create clients that automatically deserialize responses with the 
  help of [`marshmallow`](https://marshmallow.readthedocs.io/en/latest/).

## Custom CSV converter

This example converts a CSV response into a list of dictionaries for one
client. Install `uplink` and run the following Python script. It uses the
default Requests client and replaces the HTTP response with a CSV fixture,
so you do not need a server or credentials.

```python
import csv
from io import StringIO
from unittest.mock import Mock, patch

from uplink import Consumer, converters, get


class CsvRows(list):
    """Rows from a CSV file with a header."""


def parse_csv(response):
    response.raise_for_status()
    return CsvRows(csv.DictReader(StringIO(response.text, newline="")))


class CsvFactory(converters.Factory):
    def create_response_body_converter(self, cls, request_definition):
        if cls is CsvRows:
            return parse_csv
        return None


class Inventory(Consumer):
    @get("stock.csv")
    def stock(self) -> CsvRows:
        """Fetch the current stock list."""


client = Inventory(base_url="https://example.com/", converter=CsvFactory())
fixture = Mock(text='item,quantity\n"Apples, green",3\nPears,5\n')
with patch("requests.Session.request", return_value=fixture):
    rows = client.stock()

assert isinstance(rows, CsvRows)
assert rows == [
    {"item": "Apples, green", "quantity": "3"},
    {"item": "Pears", "quantity": "5"},
]
```

The `CsvRows` return annotation tells Uplink which converter to look up.
Returning `None` for other types lets Uplink try the next factory.
`DictReader` uses the header as keys, preserves the comma inside the quoted
item name and leaves quantities as strings.
