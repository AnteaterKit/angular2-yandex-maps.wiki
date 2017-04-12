ya-map - компонент для создания карты
input свойства:
* [latitude]
* [longitude]
* [mapType] 
* [zoom]
* [minZoom]
* [maxZoom]
* [controls]
* [panToObjects]

events:
* mapClick - Однократное нажатие левой кнопки мыши на объекте
* actionTick - Начало исполнения нового шага плавного движения. Используется для отслеживания перемещения карты, даже перетаскивание пользователем


 Pan(){
      this.panToObjects = 
      {
         points: [ [55.751574, 37.573856], [43.134091, 131.928478] ],
         params: {}
      };
  }