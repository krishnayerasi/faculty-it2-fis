# AI Faculty Performance Evaluation System

A full-stack Flask application that evaluates faculty performance using hierarchical fuzzy inference systems. The project compares a **Type-1 (T1) fuzzy system** with an **Interval Type-2 (IT2) fuzzy system**, including uncertainty intervals, rule traces, sensitivity analysis, and explainable AI (XAI) results.

The web interface accepts five normalized Key Performance Indicators (KPIs) and presents side-by-side T1 and IT2 assessments in a responsive dashboard.

## Features

- Hierarchical two-stage fuzzy evaluation
- Type-1 Sugeno fuzzy inference engine
- Interval Type-2 fuzzy inference with Nie-Tan and Karnik–Mendel processing
- Side-by-side T1 versus IT2 comparison
- Teaching score and performance grade labels
- IT2 uncertainty intervals
- Rule firing strengths and explainable rule traces
- Local sensitivity analysis for each KPI
- Interactive sliders and responsive dashboard
- Chart-based result and sensitivity visualization
- Dark and light themes
- MATLAB reference implementations, experiments, and generated figures

## Evaluation Model

The system uses five KPIs on a scale from `0` to `100`:

| KPI | Full name |
|---|---|
| AM | Academic Management |
| SEP | Student Examination Performance |
| CL | Continuous Learning |
| AC | Activity Coordination |
| RC | Research Contribution |

### Stage 1

`AM`, `SEP`, and `CL` are combined to produce a Teaching Score.

```text
Teaching Score = FIS(AM, SEP, CL)
```

### Stage 2

The Teaching Score, `AC`, and `RC` are combined to produce the final Performance Grade.

```text
Performance Grade = FIS(Teaching Score, AC, RC)
```

Both stages contain 64 rules. This is formed from four linguistic terms—Low, Moderate, High, and Very High—enumerated over three antecedents (`4 × 4 × 4`).

The generated outputs use five label centers: Poor, Fair, Good, Very Good, and Excellent.

## Technology Stack

### Backend

- Python 3
- Flask
- NumPy
- Gunicorn

### Frontend

- HTML5
- CSS3
- JavaScript
- Chart.js
- GSAP and ScrollTrigger
- Three.js
- Lucide Icons

The frontend libraries are loaded through CDNs from `templates/index.html`. The project does not require a JavaScript package manager or a Node.js build step.

## Project Structure

```text
faculty-it2-fis/
├── app.py                 # Flask application and JSON API routes
├── t1_engine.py           # Type-1 hierarchical fuzzy engine
├── it2_engine.py          # Interval Type-2 fuzzy engine
├── requirements.txt       # Python dependencies
├── templates/
│   └── index.html         # Main web dashboard
├── static/
│   ├── css/               # Core, animation, and responsive styles
│   └── js/                # Dashboard, result, report, and XAI logic
└── MATLAB/
    ├── IT1/               # Type-1 MATLAB implementation and results
    ├── IT2/               # Interval Type-2 MATLAB implementation
    ├── Additional Figures/
    ├── Images/
    └── Noise Robustness/  # Noise and robustness experiments
```

## Installation

Python 3.10 or newer is recommended.

### 1. Clone the repository

```bash
git clone https://github.com/krishnayerasi/faculty-it2-fis.git
cd faculty-it2-fis
```

### 2. Create a virtual environment

**Linux/macOS:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows:**

```bash
python -m venv .venv
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

The Python dependencies are:

```text
Flask >= 3.0, < 4.0
NumPy >= 1.26, < 3.0
Gunicorn >= 21.2, < 22.0
```

## Running Locally

```bash
python app.py
```

Open <http://localhost:5000> in your browser.

Flask runs in debug mode when launched through `app.py`.

## API Usage

### Evaluate faculty performance

**Endpoint:** `POST /api/evaluate`

**Content-Type:** `application/json`

```bash
curl -X POST http://localhost:5000/api/evaluate \
  -H "Content-Type: application/json" \
  -d '{"AM":80,"SEP":70,"CL":90,"AC":60,"RC":75}'
```

### Example request

```json
{
  "AM": 80,
  "SEP": 70,
  "CL": 90,
  "AC": 60,
  "RC": 75
}
```

### Example response fields

```json
{
  "success": true,
  "inputs": {
    "AM": 80,
    "SEP": 70,
    "CL": 90,
    "AC": 60,
    "RC": 75
  },
  "T1": {
    "TeachingScore": 74.2,
    "PerformanceGrade": 80.1,
    "PerformanceLabel": "VeryGood"
  },
  "it2": {
    "TeachingScore": 73.8,
    "PerformanceGrade": 79.6,
    "PerformanceLabel": "VeryGood",
    "Interval": [75.0, 84.0]
  }
}
```

Exact values depend on the active rule firing strengths and engine implementation.

### Health check

**Endpoint:** `GET /api/health`

```bash
curl http://localhost:5000/api/health
```

## Python Engine Usage

The engines can also be used directly without Flask:

```python
from t1_engine import T1FacultyEvaluator
from it2_engine import IT2FacultyEvaluator

profile = {
    "AM": 80,
    "SEP": 70,
    "CL": 90,
    "AC": 60,
    "RC": 75,
}

t1 = T1FacultyEvaluator()
t1_result = t1.evaluate(**profile)

it2 = IT2FacultyEvaluator(delta=6)
it2_result = it2.evaluate(**profile)

print(t1_result["Explanation"])
print(it2_result["Explanation"])
```

### T1 engine smoke test

```bash
python t1_engine.py
```

### IT2 engine regression checklist

```bash
python it2_engine.py
```

The IT2 checklist validates boundary membership behavior, fuzzy-set parameter monotonicity, and end-to-end evaluation.

## Production Deployment

A basic Gunicorn deployment is:

```bash
gunicorn --bind 0.0.0.0:8000 app:app
```

The application has no database or external API key requirements.

Before deploying behind a reverse proxy, configure HTTPS and an appropriate Gunicorn worker count for the target host.

## MATLAB Resources

The `MATLAB` directory contains reference materials for the fuzzy systems:

- Type-1 and Interval Type-2 implementations
- Synthetic faculty datasets
- Rule coverage and summary reports
- Surface plots and generated images
- Noise robustness experiments
- Additional figures and validation outputs

Run MATLAB scripts from their enclosing directories when they use relative output paths. The Python implementation is the primary source used by the Flask web application.

## Input and Error Handling

- KPI values are clipped to the range `[0, 100]`.
- Non-finite or missing values generate an API error or an engine warning, depending on the execution path.
- JSON request bodies must be objects containing the five supported KPI fields.
- Static JavaScript and CSS MIME types are explicitly configured in `app.py`.

## Contributing

1. Fork the repository.
2. Create a feature branch.
3. Make and test your changes.
4. Update this README if setup or public behavior changes.
5. Open a pull request.

## License

No license file is currently included in this repository. Contact the repository owner before using or distributing the project for purposes requiring an explicit license.
