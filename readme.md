curl -s http://127.0.0.1:8000/predict -H 'Content-Type: application/json' \
  -d '{"ctx":"今日は冬だ。","vowels":"a u i"}'


  PYTHONPATH=. uvicorn serve_api:app --host 0.0.0.0 --port 8000


  