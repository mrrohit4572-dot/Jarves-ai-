# Jerves AI

A Flutter Android starter app with a professional dark futuristic interface, multilingual UI settings (English, Hindi, Bengali), speech-to-text, text-to-speech, and locally saved chat history.

## Build an APK from your phone
1. Upload the contents of this project folder to the root of your GitHub repository (not the ZIP itself).
2. Ensure `.github/workflows/android.yml` is uploaded.
3. Open the repository Actions tab.
4. Run **Build Jerves AI APK**.
5. When the workflow succeeds, download the **Jerves-AI-APK** artifact. Extract it to get `app-release.apk`.

## Connect real AI responses
The app calls an HTTPS backend with:
`POST /chat` JSON: `{"message":"Hello","language":"English","assistant":"Jerves AI"}`
Expected response: `{"reply":"Hello! How can I help?"}`

Set the endpoint at build time using:
`flutter build apk --release --dart-define=JERVES_API_URL=https://your-domain.example/chat`

Keep your model-provider API key on your server. Never embed secret API keys in the Android app. The backend should authenticate requests, rate-limit usage, and return a `reply` field. The current app will show a setup notice until a real backend URL is configured.

## Voice and languages
The app uses Android speech recognition and text-to-speech services. Availability and Bengali/Hindi voice quality depend on the device's installed language and speech services. The selected language is used as the requested speech locale; it does not translate AI responses by itself. Configure the backend to answer in the requested language.
