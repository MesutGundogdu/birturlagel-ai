# BirTurlaGel AI

**Booking liste verir. Biz karar veririz.**
Yapay zekâ tabanlı otel **eşleştirme** demosu — *an IGO MICE company*.

> Bu proje, `birturlagel-demo`nun (editorial landing + ilk motor) profesyonelleştirilmiş,
> ayrı sürümüdür: sade tek-odak açılış + güven skoru + fiyat zekâsı + artı/eksi yorum özeti.

## Ne yapar?
Sohbet kutusuna doğal dilde tek cümle yaz — örn:
*"Antalya'da çocuklu aile için denize yakın, sessiz, 5 gece, 40 bin TL."*

Tamamen tarayıcıda (backend gerekmez):
1. **Niyet çıkarımı** — bütçe, gece, lokasyon, kişi tipi, ruh hâli, kısıtlar.
2. **Uygunluk skoru (0-100)** — ruh hâli %25 · bütçe %20 · kısıt %20 · lokasyon %20 · özellik %10 · yenilik %5.
3. **Güven skoru (/100)** — yorum tutarlılığı, fotoğraf uyumu, fiyat sapması, konum doğruluğu, iptal politikası.
4. **Fiyat zekâsı** — "bölge ortalamasının %X altında / üstünde; beklersen düşebilir".
5. **En iyi 3 öneri** — *Neden uygun · Riskler · Kimler için · Güven · Fiyat* + bir **Alternatif**.
6. **Otel detayı** — uyum + güven kırılımı çubukları, fiyat callout'u, **artı/eksi** yorum özeti.

İçerik kuralı: alkol/uygunsuz içerik yok; aile dostu / helal / sessiz öncelikli.

## Çalıştırma
```bash
npx serve .        # veya index.html'i tarayıcıda aç
```

## Gerçek Claude (opsiyonel)
[`netlify/functions/match.mjs`](netlify/functions/match.mjs) Netlify'da `ANTHROPIC_API_KEY` tanımlıysa
gerçek Claude'a sorar; tanımlı değilse ön yüz **otomatik yerel motora düşer**
(konsoldaki "motor: yerel/Claude" göstergesi). Açmak için:
Netlify → Site settings → Environment variables → `ANTHROPIC_API_KEY = sk-ant-...` → yeniden deploy.

## Mimari / yol haritası
- Yüklenen ürün raporu işlendi: [`docs/URUN-RAPORU.md`](docs/URUN-RAPORU.md)
- 30 reponun sentezi + katmanlı mimari: [`docs/STRATEJI.md`](docs/STRATEJI.md)
- Çok-ajanlı referans backend (FastAPI + LangGraph): [`services/ai/`](services/ai/)

## Kardeş proje
- `birturlagel-demo` — ilk editorial landing sürümü (ayrı repo / ayrı URL).
