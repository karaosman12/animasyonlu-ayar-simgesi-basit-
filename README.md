# Animasyonlu Ayar Simgesi (CSS + HTML)

Bu proje, **HTML ve CSS kullanarak animasyonlu bir ayar (gear) simgesi** oluşturmayı hedefler. Simge, hover veya sürekli animasyonla dönebilir ve renk değişimi eklenerek görsel efektler artırılabilir.

---

## 🛠️ Kullanılan Teknolojiler

- HTML5
- CSS3
  - `@keyframes` ile animasyon
  - `transform` (rotate, translate)
  - `animation` ve `transition`
  - `currentColor` ile dinamik renk kontrolü

---

## 🔹 Özellikler

1. **Merkezdeki daire:** Ayarın merkez noktası olarak görev yapar.
2. **Dişler:** `.d` sınıfındaki elemanlar ile simgedeki dişler oluşturuldu.
3. **Hover efektleri:**
   - Glow efekti (`box-shadow`)  
   - Renk geçişi (`animation` ile)
4. **Animasyon:**
   - `.div` ana elemanı döndürür
   - `alternate` yerine sürekli rotation ile doğal dönüş
5. **Renk animasyonu:**
   - Parent `.div` üzerinden `currentColor` kullanılarak dişlerin rengi senkronize edilir
6. **Responsive:** `transform` ve `%` ile konumlandırma

---
