# Ürün Raporu — AI Tabanlı Otel Eşleştirme (işlenmiş)

> Bu doküman, yüklenen **"AI Tabanlı Turizm / Otel Eşleştirme Platformu"** raporunun özünü
> ve bu rapordan **siteye fiilen eklenen** özellikleri kaydeder.
> İlgili mimari sentez: [`STRATEJI.md`](STRATEJI.md).

## Büyük resim
Booking/Expedia/Trivago **listeler**. Yeni nesil ürün ise kullanıcı adına **karar verir**:
niyeti anlar → otelleri uygunlukla sıralar → yorumları özetler → fiyatı analiz eder → **en iyi 3** seçeneği gerekçesiyle sunar.

> **Konumlandırma:** *"Booking liste verir. Biz karar veririz."* (sitenin yeni hero başlığı)

## Rapordan siteye eklenenler (✅ = bu sürümde canlı)

| Rapor fikri | Durum | Nerede |
|-------------|-------|--------|
| Doğal dil → niyet çıkarımı (şehir, bütçe, tip, öncelik, süre, hariç tutma) | ✅ | hero arama + `parseIntent` |
| Çok kriterli **uygunluk skoru** (0-100) | ✅ | `scoreHotel` (ruh hâli/bütçe/kısıt/lokasyon/özellik) |
| **En iyi 3** + "Neden / Risk / Kimler için / Alternatif" | ✅ | öneri kartları |
| **Güven skoru** (yorum tutarlılığı, fotoğraf uyumu, fiyat sapması, konum, iptal) → /100 | ✅ | `trustScores` · kart rozeti + modal kırılımı |
| **Fiyat zekâsı** (Hopper tarzı: "normalin %X altında / beklersen artar") | ✅ | `priceIntel` · kart + modal |
| **Yorum özeti — artı/eksi** (övgüler vs şikâyetler) | ✅ | modal "Misafirler ne seviyor / Şikâyet" |
| Otel detay dosyası (uyum + güven + fiyat + pros/cons tek ekranda) | ✅ | detay modalı |
| Sade, tek-odak açılış (tek büyük arama kutusu) | ✅ | yeni hero |
| Gerçek Claude (anahtar varsa) / yoksa yerel motor | ✅ | `netlify/functions/match.mjs` |
| Çok-ajanlı referans backend (FastAPI + LangGraph) | ✅ | `services/ai/` |

## Rapordaki skor ağırlıkları (referans)
Bütçe %20 · Lokasyon %20 · Yorum %20 · Aile/çocuk %15 · Yemek %10 · Sessizlik %10 · Fiyat/perf %5.
*(Sitedeki canlı motor benzer bir ağırlıklandırma kullanır; gerçek backend bu formülü birebir uygular.)*

## Yol haritası (rapordan)
- **v2:** Google Maps, gerçek yorum analizi (Tripadvisor/Google), otel fiyat API, kullanıcı hesabı, favoriler, WhatsApp/Telegram teklif.
- **v3:** Partner otel paneli, komisyon modeli, dinamik fiyat alarmı, çok dilli destek.
- **Niş pazar önerisi:** **Türkiye ↔ İran ↔ Dubai** hattı — Türkçe/Farsça/İngilizce; yerel ödeme avantajı.

## Gelir modeli (rapordan)
Komisyon · Lead satışı · Premium abonelik (fiyat alarmı, gizli fırsat, AI danışman) · B2B otel paneli (yorum analizi, rakip fiyat, talep tahmini).
