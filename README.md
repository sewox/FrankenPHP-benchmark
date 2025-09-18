# 🚀 FrankenPHP vs. Nginx vs. Apache Benchmark

Bu repo, PHP dünyasının popüler sunucuları olan FrankenPHP, Nginx ve Apache'nin performansını çeşitli senaryolar altında karşılaştırmak için oluşturulmuştur. Tüm testler, adil ve tekrarlanabilir bir ortam sağlamak amacıyla Docker üzerinde yapılandırılmıştır.

Bu benchmark testinin sonuçları ve detaylı analizi, ilgili blog yazısında paylaşılmıştır. https://medium.com/@sewox/frankenphp-vs-nginx-vs-apache-the-next-gen-speed-demon-or-just-a-myth-cf06f372ea13

## 🛠️ Kullanılan Teknolojiler

- **Docker & Docker Compose**: Test ortamını izole etmek ve yönetmek için
- **PHP 8.3**: Tüm testlerde kullanılan PHP sürümü
- **FrankenPHP**: Caddy tabanlı modern PHP uygulama sunucusu
- **Nginx**: Yüksek performanslı web sunucusu ve reverse proxy
- **Apache**: Dünyanın en yaygın web sunucularından biri
- **Bombardier**: Testleri gerçekleştirmek için kullanılan HTTP benchmark aracı

## 🏁 Başlarken

Bu benchmark'ı kendi makinenizde çalıştırmak için aşağıdaki adımları takip edebilirsiniz.

### Gereksinimler

- Docker Desktop'ın sisteminizde kurulu olması gerekmektedir

### Kurulum

1. Repoyu klonlayın:

```bash
git clone https://github.com/sewox/FrankenPHP-benchmark.git
```

2. Proje dizinine gidin:

```bash
cd FrankenPHP-benchmark
```

3. Tüm servisleri Docker Compose ile ayağa kaldırın:

```bash
docker compose up -d --build
```

Bu komut, gerekli tüm imajları indirip inşa edecek ve container'ları arka planda başlatacaktır.

## 🧪 Benchmark Testlerini Çalıştırma

Tüm testler, benchmark-tool servisi üzerinden bombardier kullanılarak çalıştırılır.

### Senaryo 1: Merhaba Dünya (Ham Performans)

Bu test, sunucuların temel istek karşılama kapasitesini ölçer.

```bash
# FrankenPHP
docker compose run --rm benchmark-tool -c 100 -d 10s http://frankenphp:80/?action=hello

# Nginx
docker compose run --rm benchmark-tool -c 100 -d 10s http://nginx:80/?action=hello

# Apache
docker compose run --rm benchmark-tool -c 100 -d 10s http://apache:80/?action=hello
```

### Senaryo 2: CPU Yoğun İşlem (Fibonacci Testi)

Bu test, ağır bir PHP betiği altında sunucuların işlemci verimliliğini ölçer.

```bash
# FrankenPHP
docker compose run --rm benchmark-tool -c 20 -d 20s http://frankenphp:80/?action=cpu

# Nginx
docker compose run --rm benchmark-tool -c 20 -d 20s http://nginx:80/?action=cpu

# Apache
docker compose run --rm benchmark-tool -c 20 -d 20s http://apache:80/?action=cpu
```

### Senaryo 3: I/O Yoğun İşlem (Dosya Okuma/Yazma)

Bu test, diskten okuma/yazma gibi bekleme gerektiren işlemlerde sunucuların performansını ölçer.

```bash
# FrankenPHP
docker compose run --rm benchmark-tool -c 100 -d 10s http://frankenphp:80/?action=io

# Nginx
docker compose run --rm benchmark-tool -c 100 -d 10s http://nginx:80/?action=io

# Apache
docker compose run --rm benchmark-tool -c 100 -d 10s http://apache:80/?action=io
```
## 📊 Sonuçlar (Apple M1 Pro 16GB RAM)

Yapılan testler sonucunda elde edilen saniyedeki istek sayısı (RPS) değerleri aşağıdaki gibidir.

### "Merhaba Dünya" Sonuçları

| Sunucu | Saniyedeki İstek (RPS) |
|--------|------------------------|
| Nginx + PHP-FPM | ~21,303 |
| FrankenPHP (Optimize) | ~5,893 |
| FrankenPHP (Varsayılan) | ~4,293 |
| Apache + PHP-FPM | ~3,905 |

### CPU Yoğun İşlem Sonuçları

| Sunucu | Saniyedeki İstek (RPS) |
|--------|------------------------|
| Apache + PHP-FPM | ~13.43 |
| Nginx + PHP-FPM | ~13.36 |
| FrankenPHP | ~12.64 |

### I/O Yoğun İşlem Sonuçları

| Sunucu | Saniyedeki İstek (RPS) |
|--------|------------------------|
| Nginx + PHP-FPM | ~11,443 |
| Apache + PHP-FPM | ~4,163 |
| FrankenPHP | ~3,935 |


## 🤝 Katkıda Bulunma

Katkılarınız bu projeyi daha da iyi hale getirecektir. Lütfen bir Pull Request açmaktan veya bir Issue oluşturmaktan çekinmeyin.

1. Projeyi Fork'layın
2. Yeni bir dal oluşturun (`git checkout -b feature/AmazingFeature`)
3. Değişikliklerinizi yapın ve Commit'leyin (`git commit -m 'Add some AmazingFeature'`)
4. Dalınızı Push'layın (`git push origin feature/AmazingFeature`)
5. Bir Pull Request açın

## 📜 Lisans

Bu proje MIT Lisansı ile lisanslanmıştır. Daha fazla bilgi için LICENSE dosyasına bakınız.

## 📞 İletişim

**Sercan KARA** - [@sewox](https://github.com/sewox)