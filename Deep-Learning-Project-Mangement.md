Teams:

Tasks:

Project Structure:
Web Backend
`
api/                        # Code for serving predictions as a REST API.
    tests/test_app.py           # Test that predictions are working
    Dockerfile                  # Specificies Docker image that runs the web server.
    __init__.py
    app.py                      # Flask web server that serves predictions.
    serverless.yml              # Specifies AWS Lambda deployment of the REST API.
`
Data (typically not under version control, dictionary should be under version control)
`
data/
    raw/
training/



`


Project Configuration:

Links:
* https://papers.nips.cc/paper/5656-hidden-technical-debt-in-machine-learning-systems.pdf
