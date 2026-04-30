# Türkçe Transkript

Türkçe konuşma tanıma (ASR) için Wav2Vec2 modelinin fine-tuning deneyleri. Mozilla Common Voice Türkçe veri seti kullanılarak gerçekleştirilmiştir.

## İçerik

- `TurkceTranskript.ipynb` — Veri ön işleme ve Wav2Vec2 fine-tuning pipeline'ı
- `modelDenemesi.ipynb` — Model denemesi ve değerlendirme
- `train_processed_updated.csv` / `test_processed_updated.csv` — İşlenmiş eğitim/test veri setleri

## Teknolojiler

- **Transformers / Wav2Vec2** — Ses tanıma modeli
- **Hugging Face Datasets** — Veri seti yönetimi
- **PyTorch** — Model eğitimi
- **Pandas / NumPy** — Veri işleme

## Kullanım

1. Gerekli kütüphaneleri yükle: `pip install transformers datasets torch torchaudio`
2. Notebook'ları Jupyter Lab/Notebook ile aç
3. Veri yollarını kendi ortamına göre güncelle
