# LMS Training Portal

A modular FastAPI foundation for the LMS Training Portal: courses, private learning content, enrollment, progress, assessments, assignments, grading, certificates, discussions, notifications, reporting, and administration.

## References

- [Product Requirements Document](https://akshaykumarbmaifx.atlassian.net/wiki/spaces/LMS945/pages/164060)
- [Architecture Plan](https://akshaykumarbmaifx.atlassian.net/wiki/spaces/LMS945/pages/196748)

## Current foundation

- FastAPI application skeleton in `app/main.py`
- Python dependencies in `requirements.txt`
- Multi-stage container build in `Dockerfile`
- CI workflow in `.github/workflows/ci.yml`
- Immutable architecture reference in `docs/ARCHITECTURE.md`

## Local run

```bash
pip install -r requirements.txt
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

The production design and implementation guidance are documented in `docs/ARCHITECTURE.md`.
