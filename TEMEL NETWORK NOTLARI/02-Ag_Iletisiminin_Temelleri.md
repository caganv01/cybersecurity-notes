# IP Adresi Nedir?

IP (Internet Protocol), ağlar arasında paketlerin iletilmesinde kullanılan protokoldür. IP adresi ise bir ağ arayüzünü adreslemek için kullanılır. Bir cihazın birden fazla arayüzü ve IP adresi olabilir.

Nasıl ki bir mektubun doğru yere ulaşabilmesi için adres bilgisi gerekiyorsa, ağ iletişiminde de kaynak ve hedef adreslerine ihtiyaç vardır.

## IP adresinin temel görevleri

- Ağ arayüzlerini adreslemek.
- Paketlerin kaynak ve hedefini belirtmek.
- Yönlendiricilerin paketleri hedef ağa iletmesine yardımcı olmak.

## IPv4 ve IPv6

IP'nin iki ana sürümü IPv4 ve IPv6'dır.

### IPv4

- 32 bit uzunluğundadır.
- Noktalarla ayrılmış dört oktet olarak ondalık biçimde gösterilir.
- Örnek: `192.168.1.154`.

IPv4 adres uzayı yaklaşık 4,3 milyar adres içerir. Bunların tamamı genel internette kullanılabilir adresler değildir.

### Public ve private IPv4 adresleri

**Public adresler**, genel internette yönlendirilebilir adreslerdir. Bir public IP'ye sahip olmak, cihazdaki her servise dışarıdan erişilebildiği anlamına gelmez; güvenlik duvarı ve servis ayarları da belirleyicidir.

**Private adresler**, özel ağlarda kullanılır ve genel internette yönlendirilmez. Farklı özel ağlar aynı adresleri kullanabilir.

RFC 1918'de tanımlanan private IPv4 aralıkları:

| CIDR | Adres aralığı |
| --- | --- |
| `10.0.0.0/8` | `10.0.0.0 – 10.255.255.255` |
| `172.16.0.0/12` | `172.16.0.0 – 172.31.255.255` |
| `192.168.0.0/16` | `192.168.0.0 – 192.168.255.255` |

Public/private ayrımı dışında loopback, link-local ve multicast gibi özel amaçlı adresler de vardır.

### IPv6

IPv6, daha geniş bir adres uzayı sunar.

- 128 bit uzunluğundadır.
- İki noktayla ayrılan hexadecimal gruplarla gösterilir.
- Örnek: `2001:0db8:85a3:0000:0000:8a2e:0370:7334`.

IPv6 adresleri yalnızca unicast değildir; multicast ve anycast adresleme de bulunur.

## Güvenlik açısından IP adresleri

IP adresleri; servis incelemelerinde, port taramalarında ve log analizlerinde kaynak veya hedefi belirlemek için kullanılır.

Bununla birlikte bir IP adresi tek başına bir kişinin kimliğini kanıtlamaz:

- **NAT**, ağlar arasında adres dönüşümü yapar.
- **Proxy ve VPN**, hedefin gördüğü kaynak adresini değiştirebilir.
- **IP spoofing**, paketlerdeki kaynak IP adresinin sahte olarak yazılmasıdır.

Bu yöntemlerin işlevleri farklıdır; logları değerlendirirken ağın yapısını da dikkate almak gerekir.

## Kaynaklar

- [RFC 1918 — Private IPv4 adresleri](https://www.rfc-editor.org/rfc/rfc1918)
- [RFC 4291 — IPv6 adresleme mimarisi](https://www.rfc-editor.org/rfc/rfc4291)

- [RFC 3022 — NAT](https://www.rfc-editor.org/rfc/rfc3022)
- [RFC 2827 — Kaynak IP sahteciliği](https://www.rfc-editor.org/rfc/rfc2827)
