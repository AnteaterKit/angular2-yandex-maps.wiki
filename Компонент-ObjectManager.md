<ya-map [latitude]="lt" [longitude]="lg" [mapType]="maptype" (mapClick)="mapClickEventHandler(m, $event)" (actionTick)="actionTick(m, $event)" >
                <ya-object-manager [datasource]="markerObjects" [gridSize]="50" [clusterize]="true">
                </ya-object-manager>
              </ya-map>