# oyun.html
Kodun Kısaca Nasıl Çalıştığı
Görünüm ve Sahne (<style> ve <canvas>): Sayfa ortalanmış koyu bir arka plana sahip ve içinde 800x400 boyutunda, gökyüzü mavisi bir oyun alanı (#gameCanvas) bulunuyor.

Karakter ve Fizik (player ve update): Kırmızı kare (player), her karede yerçekimi (gravity) etkisiyle aşağı çekiliyor ve zeminle temas edince duruyor. Space tuşuna basıldığında ve karakter yerdeyse yukarı doğru zıplama hızı (-jumpForce) veriliyor.

Engeller ve Puan (obstacles): Belirli aralıklarla (obstacleTimer % 100 === 0) ekranın sağından rastgele boyutlarda yeşil kare engeller üretiliyor ve sola doğru kaydırılıyor. Bir engel ekranın solundan çıkarsa listeden silinip puana +10 ekleniyor.

Çarpışma ve Oyun Sonu: Karakter ile bir engelin dikdörtgen alanları kesişirse (isGameOver = true) puanı gösteren bir uyarı (alert) çıkıyor ve sayfa yenilenerek (location.reload()) oyun baştan başlıyor.

Döngü (requestAnimationFrame(update)): Her karede ekran temizleniyor, konumlar güncelleniyor ve karakter, engeller ile güncel puan yeniden çiziliyor.

Küçük Bir Dikkat Noktası
Kodda score değeri Math.floor(score) ile gösterilse de artırılırken += 10 kullanıldığı için puan her engelde 10'ar 10'ar artar; isterseniz zamanla puan artışı veya engellerin hızlanmasını (gameSpeed) da kolayca ekleyebilirsiniz.
