# SANTIKA v3.0 — Streamlit Dashboard

**Sistem Audit Nasional Terintegrasi untuk Identifikasi Kontradiksi Akuntabel**  
Berliana Destari Hermansyah | SD2026020000566

## Setup Lokal

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Deploy ke Streamlit Community Cloud

1. Upload folder ini ke GitHub repository (public)
2. Buka [share.streamlit.io](https://share.streamlit.io)
3. Connect repo → pilih `app.py` sebagai main file
4. Deploy!

## Struktur

```
santika_streamlit/
├── app.py              # Main Streamlit app
├── requirements.txt    # Dependencies
├── README.md
└── data/
    ├── audit_findings.json   # 37 kontradiksi terdeteksi
    ├── dibi_trends.json      # Tren DIBI 2008-2024
    ├── under_reporting.json  # 8 provinsi under-report
    ├── ri_per_tahun.json     # CI/CSI/RI per tahun
    └── kg_data.json          # Knowledge graph structure
```

## Halaman

| Halaman | Fitur |
|---------|-------|
| Contradiction Pulse | Dashboard utama, pipeline, kritis findings |
| Knowledge Graph | Graf interaktif Plotly, filter by type |
| Audit Findings | 37 findings dengan filter severity+hazard |
| Tren Bencana | Time series DIBI 2008-2024, anomali |
| Under-reporting | 8 provinsi, bar BNPB vs DIBI |
| Rekomendasi | 3 kebijakan berbasis audit KG |

## Metodologi

- **Rule Engine**: Q75/P25 threshold empiris per provinsi/hazard
- **Panel Regression**: OLS HC3, Model 3b (Hazard+Provinsi FE)
- **Knowledge Graph**: NetworkX → Plotly interactive
- **Moran's I**: I=0.1233, p=0.0010 (999 permutasi)
- **CI**: 0.875 · **CSI**: 0.735 · **RI**: 0.805
