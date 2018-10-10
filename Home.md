# nedir?
* Bütün sistem akışının tek bir hatadan tamamen etkilenmesi kısmen önlemek.
* Monolith uygulamalarda yaşanan hatalarda uygulamanın tamamen cevap vermemesi, network split'ler veya efectif olarak resourceların kullanılamaması sorunlarına çözüm olarka microservis mimarileri geliştirilmiştir.
* Uygulamaları daha dayanıklı ve esnek (Resilience) yapmaktadır.


# ne için kullanılır?

# Terimler?
* Circuit Breaker: uygulamaların birbirleri ile veya remote servislerle iş birliğinde iken network splits, timeouts veya aşırı yüklenmesi gidi durumlardan kaynaklanan transient hatalarına bir süre sonra dur demek için kullanılır.
* * Close: circuit breaker kapalıdır ve tüm requestler başarıyla gerçekleşmektedir.
* * Open: circuit breaker açılmıştır ve başarısız gerçekleşen requestleri  kendisine set edilen süre kadar kesmiştir.
* * Half-Open: circuit breaker hatanın hala devam edip etmediğini anlayabilmek için bir kaç requestin gerçekleşmesine izin vermektedir. Eğer hata sona erdi ise modu'nu close, devam ediyor ise open moduna alır.

* Retry Mechanism: 
* Fallback : 

# Uygulama
