# Smart ATS: Resume Match Checker

A small Streamlit app that compares a resume with a job description. Upload a PDF resume, paste the job description, and Google Gemini returns:

- a match percentage
- the keywords missing from the resume
- a short profile summary

This was an early experiment. I later built [ResumeIQ](https://resumeiqai.in), a full AI resume assistant.

## Run it

You need a Google Gemini API key.

```bash
git clone https://github.com/nxveenx/ATS_TRACKER.git
cd ATS_TRACKER
pip install -r requirements.txt
cp .env.example .env        # then add your own key
streamlit run app.py
```

The app was written for the `gemini-pro` model. If Google no longer serves it, change the model name in `app.py`.

**Tools:** Python, Streamlit, Google Gemini API, PyPDF2

## License

See [LICENSE](LICENSE).
