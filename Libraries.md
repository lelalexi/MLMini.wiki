The app uses this libraries:
- SDWebImages
- SwiftLint
- Quick
- Nimble

### SDWebImages
Permite la carga asincrónica por demanda de las imágenes de los productos de la tabla de los resultados de productos se utilizó SDWebImages.
Dentro de los motivos por la cual se eligió se debe a la simplicidad para cargar imágenes por URL. No mucho menos esta librería nos facilita tener un caché de las imágenes, esto viene bien por 2 razones:
- No volver a descargar una imagen ya descargada, ahorrándonos una importante cantidad de datos de la red. 
- Al reducir el consumo de datos, disminuimos la cantidad de energía que requerimos por comunicación y procesamiento.

La integración al proyecto de la librería fue realizada mediante Carthage.

Link al repo de [SDWebImages](https://github.com/SDWebImage/SDWebImage).