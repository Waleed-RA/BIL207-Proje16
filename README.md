# Proje 16 — Depoda iki rafa ürün dağıtımı

**İstanbul Kent Üniversitesi | Bilgisayar Mühendisliği Bölümü**  
BIL207 — Sayısal Mantık Tasarımı | 2026–2027 Güz  
**Proje ekibi:** Waleed Raed Abdulaziz Ramadan · Huseyin Elhuseyin · Eymen Hamden

## 1. Problem analizi ve değişkenler

Bir teslimattaki eşit büyüklükteki kutu sayısı 0–15 arasındadır. Birinci rafın kapasitesi 5 kutudur. Kutu sayısı 5'i aşarsa ikinci raf hazırlanır. Kutular ikişerli taşındığından, en az 3 kutu varsa ve sayı tek ise tekli taşıma arabası hazırlanır. İki çıkış birbirinden bağımsızdır. Devre kombinasyoneldir.

| Giriş | Tanım |
| --- | --- |
| A | 8 ağırlıklı bit |
| B | 4 ağırlıklı bit |
| C | 2 ağırlıklı bit |
| D | 1 ağırlıklı bit |

Kutu sayısı: **N = 8A + 4B + 2C + D**.

| Çıkış | 1 koşulu | 0 koşulu |
| --- | --- | --- |
| Y1 — İkinci rafı hazırla | N ≥ 6 | N ≤ 5 |
| Y2 — Tekli taşıma arabasını hazırla | N ≥ 3 ve N tek | Diğer durumlar |

## 2. Doğruluk tablosu

| N | A | B | C | D | Y1 | Y2 |
| ---: | :-: | :-: | :-: | :-: | :-: | :-: |
| 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 2 | 0 | 0 | 1 | 0 | 0 | 0 |
| 3 | 0 | 0 | 1 | 1 | 0 | 1 |
| 4 | 0 | 1 | 0 | 0 | 0 | 0 |
| 5 | 0 | 1 | 0 | 1 | 0 | 1 |
| 6 | 0 | 1 | 1 | 0 | 1 | 0 |
| 7 | 0 | 1 | 1 | 1 | 1 | 1 |
| 8 | 1 | 0 | 0 | 0 | 1 | 0 |
| 9 | 1 | 0 | 0 | 1 | 1 | 1 |
| 10 | 1 | 0 | 1 | 0 | 1 | 0 |
| 11 | 1 | 0 | 1 | 1 | 1 | 1 |
| 12 | 1 | 1 | 0 | 0 | 1 | 0 |
| 13 | 1 | 1 | 0 | 1 | 1 | 1 |
| 14 | 1 | 1 | 1 | 0 | 1 | 0 |
| 15 | 1 | 1 | 1 | 1 | 1 | 1 |

## 3. Boolean denklemlerinin elde edilmesi

ABCD bit sırasıyla minterm numarası N'ye eşittir. (′: DEĞİL, bitişik yazım: VE, +: VEYA.)

**Y1 = Σm(6,7,8,9,10,11,12,13,14,15)**

Y1 = A′BCD′ + A′BCD + AB′C′D′ + AB′C′D + AB′CD′ + AB′CD + ABC′D′ + ABC′D + ABCD′ + ABCD

**Y2 = Σm(3,5,7,9,11,13,15)**

Y2 = A′B′CD + A′BC′D + A′BCD + AB′C′D + AB′CD + ABC′D + ABCD

## 4. Karnaugh haritaları ve sadeleştirme

Satırlar AB, sütunlar CD; Gray kodu sırası 00, 01, 11, 10'dur.

### Y1

| AB \ CD | 00 | 01 | 11 | 10 |
| --- | :-: | :-: | :-: | :-: |
| 00 | 0 | 0 | 0 | 0 |
| 01 | 0 | 0 | 1 | 1 |
| 11 | 1 | 1 | 1 | 1 |
| 10 | 1 | 1 | 1 | 1 |

- 8 hücre: (8,9,10,11,12,13,14,15) → A.
- 4 hücre: (6,7,14,15) → BC.

**Y1 = A + BC**

### Y2

| AB \ CD | 00 | 01 | 11 | 10 |
| --- | :-: | :-: | :-: | :-: |
| 00 | 0 | 0 | 1 | 0 |
| 01 | 0 | 1 | 1 | 0 |
| 11 | 0 | 1 | 1 | 0 |
| 10 | 0 | 1 | 1 | 0 |

- 4 hücre: (9,11,13,15) → AD.
- 4 hücre: (5,7,13,15) → BD.
- 4 hücre: (3,7,11,15) → CD.

**Y2 = AD + BD + CD = D(A + B + C)**

## 5. Devre tasarımı

![Dört kapılı devrenin bağlantı şeması](devre.png)

| Kapı | Türü | Girişler | Çıkış |
| --- | --- | --- | --- |
| G1 | AND (2 giriş) | B, C | BC |
| G2 | OR (2 giriş) | A, G1 | Y1 |
| G3 | OR (3 giriş) | A, B, C | A+B+C |
| G4 | AND (2 giriş) | D, G3 | Y2 |

Dört giriş ve iki çıkış tek devrede bulunur. İki AND ve iki OR kapısı kullanılır.

**CircuitVerse proje bağlantısı:** [Yayımlanan proje bağlantısını buraya ekleyin](https://circuitverse.org/simulator)

`Depo.cv` içe aktarılabilir devre taslağıdır. Şema tasarım çizimidir, CircuitVerse ekran görüntüsü değildir. Boolean denklemleri ve dosyanın bağlantı ağı 16/16 giriş kombinasyonu için hesapla doğrulanmıştır; CircuitVerse içe aktarma ve canlı simülasyon ayrıca kontrol edilmelidir.

Kaynak: BIL207_Proje_Odevleri.pdf, s. 1 ve 17 (Proje 16).
