bubblewrap init --manifest=https://finalscalcu.web.app/manifest/manifest-ko-KR.json
keytool -export -rfc -keystore android.keystore -alias android -file upload_certificate.pem
bubblewrap build

keytool -list -v -keystore android.keystore