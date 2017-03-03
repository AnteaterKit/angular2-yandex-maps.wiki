Метка на карте
Свойства:
* [latitude] 
* [longitude]
* [balloonLayout]
* [balloonContentHeader]
* [balloonContentBody]
* [balloonContentFooter]
* [draggable]
* [preset]
* [iconContent]

Events:
markerClick
dragEnd

Пример

```<ya-map [latitude]="lt" [longitude]="lg" >
                <ya-marker  
                [latitude]="m.lat"
                [longitude]="m.lng"
                [balloonContentHeader]="m.balloonHeader"
                [balloonContentBody]="m.balloonBody"
                [balloonContentFooter]="m.balloonFooter"
                [draggable]="m.draggable"
                (dragEnd)="markerDragEnd(m, $event)"
                [preset]="m.preset"
                [iconContent]="m.iconContent"
                 >
                </ya-marker>
</ya-map>
 ```