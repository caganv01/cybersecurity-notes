# Networking Nedir?
Network kelime anlamı olarak “ağ” demektir. En basit haliyle ağ; birden fazla yapının birbiriyle bağlantılı olmasıdır. Bunu arkadaş grubuna benzetebiliriz: Herkes birbiriyle iletişim kurar, bilgi paylaşır ve bu yapı bir düzen içinde ilerler.

Networking ise iki veya daha fazla cihazın belirli kurallar ve protokoller çerçevesinde birbirleriyle iletişim kurması ve veri alışverişi yapabilmesidir.

Birkaç örnek verecek olursak:

- Evdeki bilgisayarın modem üzerinden internete çıkması.
- Bir şirket içindeki çalışanların aynı dosya sunucusuna erişmesi.
- Bir web sunucusunun HTTP isteğine cevap vermesi.

Buradaki temel kavram iletişimdir. Cihazlar birbirlerini tanır, veri gönderir ve veri alır.
## Network Nasıl Çalışır?

Bir ağın nasıl çalıştığını anlayabilmek için temel kavramları bilmek gerekir. Ağ iletişimi rastgele değil, belirli bir düzen ve sıra içerisinde gerçekleşir.

Örneğin HTTPS kullanan bir siteye HTTP/1.1 veya HTTP/2 ile bağlanırken temel akış şöyledir:

- Kullanıcı tarayıcıya bir alan adı yazar.
- Tarayıcı, DNS çözümlemesiyle alan adının IP adresini öğrenir; önbellekteki sonucu da kullanabilir.
- Sunucuya TCP bağlantısı kurulur; HTTPS için TLS görüşmesi yapılır.
- HTTP isteği sunucuya gönderilir.
- Sunucu yanıt döndürür ve içerik kullanıcıya ulaşır.

HTTP/3 ise TCP yerine UDP üzerinde çalışan QUIC kullanır. Buradaki akış, web iletişimini anlamak için basitleştirilmiş bir örnektir.

## Kaynak

- [MDN — HTTP'ye genel bakış](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Overview)


- [RFC 9114 — HTTP/3](https://www.rfc-editor.org/rfc/rfc9114)
