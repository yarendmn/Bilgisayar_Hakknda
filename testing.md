# TESTİNG MANTIĞI (YAZILIM TESTLERİ)

## Testing Nedir?

Testing (test etme), geliştirilen yazılımın beklenen şekilde çalışıp çalışmadığını kontrol etme sürecidir. Yazılım içerisindeki hataları tespit etmek, mevcut özelliklerin doğruluğunu kontrol etmek ve uygulamanın güvenilirliğini artırmak amacıyla kullanılır.


Bir uygulama geliştirdiğimizi düşünelim. Uygulamamızda:
* Kullanıcı kayıt olabiliyor.
* Giriş yapabiliyor.
* Kitap ekleyebiliyor.
* Kitap silebiliyor.
Bu özelliklerin her birinin doğru çalıştığından emin olmamız gerekir.

Örneğin kullanıcı giriş yaparken doğru şifre girdiğinde sisteme girebilmeli, yanlış şifre girdiğinde ise giriş yapamamalıdır.

İşte bu davranışları kontrol etmek için testler yazarız.

**Testing neden önemlidir?**
* Kod içerisindeki hataları erken bulmamızı sağlar.
* Yeni özellik eklediğimizde eski özelliklerin bozulup bozulmadığını kontrol eder.
* Yazılımın güvenilirliğini artırır.
* Hataların kullanıcıya ulaşmasını önlemeye yardımcı olur.

## Unit Test Nedir?

Unit Test, yazılımın en küçük bağımsız parçalarını (unit) ayrı ayrı test etme yöntemidir.Genellikle fonksiyonlar, metotlar veya sınıfların belirli davranışları test edilir.

![Unit Test Örneği](https://images.openai.com/static-rsc-4/bauDT3oFPQd7Mx8LM9YyReCxA5LwjR7gsMHNPPP2YJ-bT_i73Dq-DqdKKCy0rdkyG6MpsoExH-EWmiSBSAfQ-dbLq0h9EmJ3NF4CPpPVRS7xMey6lACv11cpD8KE4R00UJtsVNVvqE1wFWOCSCr9XqEgbNEI1bZ_O15F7LLyIVQ3kYagVzkenPZA3aZYI6Er?purpose=fullsize)

Bu parçalar genellikle:
* Bir metot
* Bir fonksiyon
* Bir sınıfın belirli bir davranışı olabilir.

Örneğin; bir hesap makinesi uygulamamız olduğunu düşünelim.

```
public int Topla(int a, int b)
{
    return a + b;
}

int sonuc = Topla(5, 3);

```

Metod doğru çalıştığı takdirde sonuc 8 olacaktır. Unit Test ile metot gerçekten 8 döndürüyor mu kontrol ederiz.

```
Assert.AreEqual(8, Topla(5, 3));
```

Burada:
- Topla(5, 3) metodu çalıştırılır.
- Dönen sonuç 8 ile karşılaştırılır.
- Sonuç 8 ise test başarılı olur.
- Farklı bir sonuç gelirse test başarısız olur.

*Kısacası:* Unit Test, kodun küçük bir parçasının doğru çalışıp çalışmadığını kontrol eder.

## İntegration Test Nedir?

Integration Test, yazılım içerisindeki farklı modüllerin veya bileşenlerin birlikte doğru çalışıp çalışmadığını kontrol eder.

![İntegration Test Örneği](https://images.openai.com/static-rsc-4/gYmAKZRSEg_F-nQHxKNZbCHNORpmvZHBmtOAKz2_-1QQaORFlBKRnTael2aqj9iXGVfvkFDwzF8j89e_VdywFZCwQf3iWLqIKcEMHC41Q7ZFWma902X-ZcLJSR0bM53KLXXGbYZvy41Ufbd3ZM00SEUs2SYjK4CK_asGj46MKRFK4h7EhrWpUv3kTggKRogh?purpose=fullsize)

Bir kitap ekleme işlemini düşünelim.

Bu işlemde:
1. Kullanıcı kitap bilgilerini girer.
2. Uygulama kitap bilgilerini alır.
3. Veritabanına gönderir.
4. Veritabanı kitabı kaydeder.
Kitap ekleme metodunun tek başına çalışması yeterli değildir. Uygulamanın veritabanıyla da doğru iletişim kurması gerekir.

Integration Test tam olarak bunu kontrol eder.

*Kısacası:* Integration Test, farklı parçaların birbiriyle uyumlu çalışıp çalışmadığını kontrol eder.

## E2E (End-To-End) Test Nedir?

E2E Test, adından da anlaşılacağı üzere baştan sona test anlayışıdır. Bir uygulamanın başından sonuna kadar gerçek kullanıcı senaryolarına uygun çalışıp çalışmadığını kontrol eder.

![E2E Test Örneği](https://images.openai.com/static-rsc-4/gfsAtrDrajhlspxERUHUGa1DByBLeJtiRKZpePyg6kCQkF8Kn5uptzYLY9-aisKY8x4fmGgBnwBf0nfFFl2cdfHbGQoex8XwFy9T6oz4ii0-8L8bKty1yaNnQsoIGyaGmxbwtRq8y-SL2ASlegmZqSw_nDhnG5CfXzdlZZfMu9OFNQTbhdjZPDBIbwQQBGH4?purpose=fullsize)

Burada artık tek bir metodu veya iki modülün iletişimini değil, kullanıcının uygulama içerisindeki tüm işlem akışını test ederiz.

Örnek: Kitap takip uygulaması

Bir kullanıcının uygulamaya girdiğini düşünelim:
1. Kullanıcı giriş sayfasını açar.
2. Kullanıcı adı ve şifresini girer.
3. Sisteme giriş yapar.
4. Kitap ekleme sayfasına gider.
5. Yeni bir kitap ekler.
6. Kitabın listede göründüğünü kontrol eder.
Bu işlemlerin tamamının doğru ilerleyip ilerlemediğini E2E Test ile kontrol ederiz.

Kısacası: E2E Test, uygulamanın gerçek kullanıcı gibi baştan sona çalışmasını kontrol eder.

#### Unit, Integration ve E2E Test Arasındaki Farklar

|Test Türü |Test Edilen Alan  |  
|:---------|:-----------------|
| Unit Test | Tek bir fonksiyon veya metot|  
| Integration Test | Birlikte çalışan bileşenler | 
| E2E Test |  Uygulamanın baştan sona işleyişi |

Bu test türleri farklı seviyelerde kontrol sağlat ve birbirlerini tamamlarlar.

### Mocking Neden Kullanılır?

Mocking, test sırasında gerçek bir bağımlılık yerine onun davranışını taklit eden sahte bir nesne kullanılmasıdır.

Önce bağımlılığın ne olduğunu anlayalım.

Örneğin kitap ekleme uygulamamızda:
- Kitap ekleme metodu bulunuyor.
- Bu metot veritabanına ihtiyaç duyuyor.
Yani kitap ekleme işlemi, veritabanına bağımlıdır.

Peki biz sadece kitap ekleme metodunun doğru çalışıp çalışmadığını test etmek istiyorsak ne olacak?

Her testte gerçek veritabanına bağlanmak zorunda mıyız?

Hayır!

Mocking burada devreye girer.

Gerçek veritabanını kullanmak yerine, veritabanı gibi davranan sahte bir nesne oluşturabiliriz.

Böylece:
- Gerçek veritabanına bağlanmamıza gerek kalmaz.
- Testler daha hızlı çalışabilir.
- Test ortamını kontrol etmek kolaylaşır.
- Veritabanından kaynaklanabilecek sorunları testimizden ayırabiliriz.

**Basit bir örnek:**

Gerçek sistem:

```
Kitap Ekleme Metodu
        |
        v
Gerçek Veritabanı
```

Mock kullanılan sistem:

```
Kitap Ekleme Metodu
        |
        v
Sahte Veritabanı (Mock)

```

**Burada önemli bir ayrıntı var: Mocking, gerçek veritabanının doğru çalıştığını kanıtlamaz. Sadece test ettiğimiz kodun, belirlediğimiz sahte davranışla nasıl çalıştığını kontrol etmemizi sağlar.**