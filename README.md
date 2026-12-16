# Emtia Ticaret Asistanı · Final Projesi

Alıcıların sipariş ve hesap durumunu temsilci beklemeden öğrenmesini sağlar. Tekrarlayan destek sorularını sentetik kayıtlara ve şirket prosedürlerine göre yanıtlar. İptal ve iade işlemlerini temsilciye yönlendirir, başkasına ait bilgi taleplerini reddeder.

[agentic_edu](https://github.com/YaseminOran/agentic_edu) eğitiminin final projesidir. Bu depo emtia ticaretine özgü kuralları, prosedürleri, örnek verileri ve testleri içerir.

## Teknolojiler

Python, LangChain, Ollama (Qwen ve BGE-M3), FAISS ile prosedür arama.

## Kurulum ve çalıştırma

Python 3.12 ve [Ollama](https://ollama.com/download) kurulu olmalı.

```bash
python -m pip install -r requirements.txt
ollama pull qwen3.5:4b
ollama pull bge-m3
python final/alan_kontrol.py final/emtia_ticaret/alan.yaml
```

`.env` dosyasındaki ALAN VE OLLAMA_URL satırlarını güncelleyin. Hazır prosedür indeksi depoya dahildir.

`agentic_edu` klasöründe iki terminal açıp her ikisinde de sanal ortamı etkinleştirin.

```bash
# Terminal 1
python -m uvicorn mock_api.main:app --port 8000
```

```bash
# Terminal 2
python -m streamlit run app.py
```

## Örnek kullanım
<img width="1007" height="941" alt="tekli" src="https://github.com/user-attachments/assets/fcb1fdcd-3d56-4822-bc7d-2bcb5ff84545" />
<img width="997" height="941" alt="coklu" src="https://github.com/user-attachments/assets/26d9fad5-492a-40d1-bbc5-0da999d370f7" />

Her iki mod da beş test senaryosunda %100 kategori ve davranış doğruluğu sağladı. Tek ajan, aynı doğruluğa daha kısa sürede ve daha düşük maliyetle ulaştığı için tercih edildi.
