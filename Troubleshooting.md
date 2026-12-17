# Troubleshooting

## Frontend issue
```bash
npm install
npm run dev
```

## Build issue
```bash
npm run build
npm run lint
```

## AI server offline
```bash
curl http://127.0.0.1:8080/health
```

## Android connection issue
Inside Android WebView, 127.0.0.1 refers to the Android device. Check API reachability and Android network security configuration.

## Upload issue
Current supported files: TXT, MD, CSV and JSON, maximum 1 MB. PDF parsing and OCR are not included in the current workflow.
