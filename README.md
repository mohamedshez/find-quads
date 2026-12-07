<div align="center">

<img src="frontend/images/logo.png" alt="Site logo" height="112">

# Find Quads

`GA` **`GGGG`** `AGATT` **`GGGG`** `TTCGG`

**Give it DNA sequences. It finds every run of four Gs.**

![Python 3](https://img.shields.io/badge/Python-3-009688?style=flat&labelColor=3b1f5b&logo=python&logoColor=white)
![FastAPI backend](https://img.shields.io/badge/FastAPI-backend-7952b3?style=flat&labelColor=3b1f5b&logo=fastapi&logoColor=white)
![jQuery 3.6](https://img.shields.io/badge/jQuery-3.6-0769ad?style=flat&labelColor=3b1f5b&logo=jquery&logoColor=white)
![Bootstrap 5.1](https://img.shields.io/badge/Bootstrap-5.1-ff6384?style=flat&labelColor=3b1f5b&logo=bootstrap&logoColor=white)
![Chart.js 3.6](https://img.shields.io/badge/Chart.js-3.6-009688?style=flat&labelColor=3b1f5b&logo=chartdotjs&logoColor=white)

</div>

G-quadruplexes are four-stranded shapes that DNA can fold into where it is rich in guanine, the **G** in A, C, G and T. This demo looks for a simple sign of them: `GGGG`.

## One sequence, step by step

```text
position   0         1
           01234567890123456789
sequence   GAGGGGAGATTGGGGTTCGG
             ^^^^     ^^^^
found        2–5      11–14          count: 2
```

- Positions start at 0.
- Runs don't overlap. Eight Gs in a row count as two.
- Sequences without `GGGG` are left out of the results.

## See it working

[![Watch the demo on YouTube](https://img.youtube.com/vi/51g3W9bLeeg/0.jpg)](https://youtu.be/51g3W9bLeeg)

The page loads 27 sample sequences that you can edit. It sends them to the API, then shows the positions in a table and the counts in a chart. It has light and dark themes.

## Run it

You need Python 3 and [Node.js](https://nodejs.org), and two terminals.

**Terminal 1: the API**

```sh
git clone https://github.com/mohamedshez/find-quads.git
cd find-quads/backend
pip install fastapi "uvicorn[standard]"
uvicorn main:app --reload
```

**Terminal 2: the page**

```sh
cd find-quads/frontend
npx live-server
```

| Open | To see |
| --- | --- |
| <http://localhost:8080> | The page |
| <http://localhost:8000/docs> | The API, with a form to try it |

## Ask the API yourself

| Request | Returns |
| --- | --- |
| `GET /` | A welcome message and the API's links |
| `GET /quadruplex` | The 27 sample sequences |
| `POST /quadruplex` | The runs found in the sequences you send |

```sh
curl -X POST http://localhost:8000/quadruplex \
  -H "Content-Type: application/json" \
  -d '{"sequences": [{"name": "seq10", "sequence": "GAGGGGAGATTGGGGTTCGG"}]}'
```

```json
{
  "sequences": [
    {
      "name": "seq10",
      "count": 2,
      "quadruplexes": [{"start": 2, "end": 5}, {"start": 11, "end": 14}]
    }
  ]
}
```

## Tests

From the `backend` folder:

```sh
pip install pytest httpx
pytest -v
```

They cover the welcome message and all 27 samples, but not every edge case.

## Planned

- **A reworked interface.** The current one looks dated and needs a proper redesign.

More detail: [backend notes](backend/README.md) · [frontend notes](frontend/README.md)
