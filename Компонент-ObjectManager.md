Менеджер объектов ObjectManager — это простой в использовании инструмент, предназначенный для управления большим числом объектов на карте. Он позволяет добавлять на карту более тысячи объектов, управлять их видимостью и при необходимости кластеризовать, обеспечивая при этом приемлемую производительность.

https://tech.yandex.ru/maps/doc/jsapi/2.1/dg/concepts/object-manager/about-docpage/

<ya-map [latitude]="lt" [longitude]="lg" [mapType]="maptype" (mapClick)="mapClickEventHandler(m, $event)" (actionTick)="actionTick(m, $event)" >
                <ya-object-manager [datasource]="markerObjects" [gridSize]="50" [clusterize]="true">
                </ya-object-manager>
              </ya-map>