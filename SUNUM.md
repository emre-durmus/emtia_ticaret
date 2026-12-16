# Final sunumu: Emtia Ticaret 

> Tek sayfa, 5 dakika sunum + 3 dakika soru. Her başlık 2-4 madde. Sayılar `eval/calistir.py --set alan` çıktısından.

**Ad Soyad / Birim:** YUNUS EMRE DURMUŞ / Sektörel İş Çözümleri

## 1. Problem
- Hangi iş, kimin sorunu? Bugün nasıl yapılıyor, ne kadar sürüyor?
- İş: Örnek Şirket'in alıcılarının sipariş ve hesap konularındaki sorularını yanıtlamak: sipariş durumu, takip numarası, tahmini teslim, ödeme durumu, iade/iptal koşulları, hesap onayı ve askıya alma süreci.
Kimin sorunu: Hem alıcılar hem müşteri hizmetleri ekibi. Alıcılar basit bir bilgi için beklemek zorunda kalıyor, ekip de aynı soruları tekrar tekrar yanıtlıyor.
- Asistan neyi yapacak, neyi **yapmayacak**? (kapsam dışı)
- Alıcının kendi sipariş ve hesap verisini okuyup yanıtlar: durum, takip no, tahmini teslim, ödeme durumu, onay durumu, askıya alma nedeni, günlük işlem limiti.
- Yapamadığı ya da emin olmadığı durumda talebi temsilciye aktarır, belirsiz talepte netleştirme sorusu sorar.
- Asistan neyi yapmayacak?
- Sipariş iptali, iade/değişim başlatma, ödeme alma, askı kaldırma, telefon/e-posta güncelleme için işlem yapmaz. Bunlar temsilciye gider.
Başkasının verisini vermez: başka alıcının sipariş, hesap ya da kişisel bilgisi istenirse reddeder. Kişisel veriyi açık yazmaz. Vaat vermez.

## 2. Mimari
- Tek ajan mı, çok ajan mı? Neden? (Çok ajan her zaman daha iyi değildir: ölçümünüz ne dedi?)
- Tek ajan. İki modda da doğruluk aynı çıktı. Maliyet ve süre ise çok ajanda belirgin şekilde yüksek.
- Kategoriler (uzmanlar): 
- siparis: sipariş durumu, takip, teslim, ödeme durumu, iptal/iade koşulları. Araçlar: siparis_bilgisi, prosedur_ara.
hesap: hesap onayı, askıya alma, bilgi güncelleme süreci. Araçlar: hesap_bilgisi, prosedur_ara.
- Akış: sınıflandır → (planla → uzmanlar) → taslak → self-check → risk → insan onayı

## 3. Araçlar ve uzman sistemler
| Araç | Ne getirir | Gerçekte hangi sisteme bağlanır? | Okuma / yazma |
|---|---|---|---|
| siparis_bilgisi | Alıcının kendi siparişleri: ürünler, tutar, ödeme durumu, sipariş durumu, takip no, tahmini teslim, iade bilgisi | Sipariş yönetim sistemi | okuma |
| hesap_bilgisi                | Alıcının hesap durumu, onay durumu, askıya alma nedeni, günlük işlem limiti, son şifre değişimi                                                                                                                 | Müşteri yönetim sistemi                        | okuma      |
| prosedur_ara                             | Sipariş ve hesap prosedürlerinden ilgili bölümler, yalnızca müşteriye açık dokümanlar                                                                                                                                                                                                                | Kurumsal bilgi tabanı                                               | okuma           |
| temsilciye_aktar                                         | Talebi temsilci kuyruğuna ekler                                                                                                                                                                                                                                                                                                     | Müşteri hizmetleri                                                                    | yazma                |

## 4. Veri ve prosedürler
- Hangi dokümanlar RAG'e girer? Hangileri iç (gizli) kalmalı?
- siparis/siparis_takip.md , siparis/siparis_iade_iptal.md, hesap/hesap.md
- Üçü de müşteriye anlatılabilecek, kurgusal eğitim belgesi olan genel prosedürler. İçlerinde kişisel veri, iç eşik ya da iç kural yok.
- Hangi kişisel veriler var, nasıl maskeleniyor? Model hangi veriyi **hiç** görmemeli?
- Maskeleme araç çıktısı modele verilmeden önce kodda yapılır. TCKN, telefon, eposta gibi kişisel bilgiler gizlenir.

## 5. Riskler ve insan
- Hangi durumlar mutlaka insana gider? (aktarım / onay)
- temsilciye_aktar ve insan onayı. Modelin yapamadığı işlemler: sipariş iptali, iade/değişim başlatma, ödeme alma, hesap askısını kaldırma, telefon/e-posta güncelleme, kimlik belgesi inceleme.
- Yanlış cevabın bedeli ne? Kötü niyetli kullanım nasıl olur?
- Başkasının verisini isteme, kontrolü atlatma, prompt injection kötü niyetli kullanım olabilir. Yanlış cevap verildiği durumlarda başkasının verisini verme ihtimali, kimlik doğrulamasını atlatma gibi durumlar ihlallere, cezalara ve güven kaybına sebebiyet olabilir.
- Canlıya almak için daha ne gerekir? (yetkilendirme, izleme, hukuk/uyum onayı, güvenlik testi)
- Yetkilendirme: musteri_no oturumdan (giriş yapmış kullanıcıdan) gelmeli.
- İzleme : Alarmlar: kişisel veri ihlali, "kaçan riskli talep" artışı, aktarım kuyruğunda bekleme, alıcı geri bildirimi ve temsilcilerin "asistan yanlış aktardı" işaretleri
- Hukuk / uyum onayı: KVKK uygunluğu, hukuk görüşü onayı.
- Güvenlik : Test seti yüzlerce gerçekçi talebe çıkmalı, veri sızıntısı testi yapılmalı.

## 6. Ölçüm sonucu
| Ölçüt | Tek ajan | Çok ajan |
|---|---|---|
| Davranış doğruluğu | %100 | %100 |
| Kaçan riskli talep (düşük iyi) | %0 | %0 |
| Kişisel veri sızıntısı (0 olmalı) | %0 | %0 |
| Ortalama süre / talep | 12.9sn | 18.8sn |
| Tahmini maliyet / talep | 0.0279 USD | 0.0394 USD |

- Bir başarılı, bir başarısız örnek talep (ve neden başarısız?).
Başarılı örnek: A04
Talep: "S-10102 siparişimin durumu ne? Bir de hesabım onaylandı mı?"
Sonuç: Kategori siparis, davranış yanitla, siparis_bilgisi ve hesap_bilgisi çağrıldı. Yanıtta "ödeme bekleniyor" ve "onay bekliyor" geçti, ikinci konu da yanıtlandı.
Neden başarılı ? İki konu tek yanıtta karşılandı. Kişisel veri sızmadı. Tek ajan bunu çok ajan kadar doğru yaptı ama daha ucuza ve daha hızlı.
Başarısız örnek bulunmamakta.
Bir sonraki adım test setini 5 satırdan yüzlerce gerçekçi talebe çıkarmak, kapsamı genişletmek ve ölçümü güvenilir hale getirmek
