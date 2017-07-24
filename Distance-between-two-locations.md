# Distance between two locations

To get the distance between two locations (in latitude and longitude) you can use the [haversine formula](https://en.wikipedia.org/wiki/Haversine_formula).

> The haversine formula determines the great-circle distance between two points on a sphere given their longitudes and latitudes. Important in navigation, it is a special case of a more general formula in spherical trigonometry, the law of haversines, that relates the sides and angles of spherical triangles.

Fortunately there already exists a [Clojure library](https://github.com/ThomasMeier/haversine) that does this for us: [haversine](https://github.com/ThomasMeier/haversine).

To use the library add `[haversine "0.1.1"]` to the `:dependencies` of your `project.clj` file. Then you start your server or repl again to fetch the new dependency.

Now you can require the library in your code by adding it to your namespace macro at the top of your file or by executing this in your repl.

```clojure
(ns facebook-example.core
  (:require [haversine.core :as haversine]))
```

Here is an example of calculating the distance from Museumsquartier to Burggarten:

```clojure
(def mq {:latitude 48.2033369 :longitude 16.3564279})
(def bg {:latitude 48.2048528 :longitude 16.3650968})

(haversine/haversine mq bg); 0.6643769594161104 (kilometers)
````

Now let's say you are building a game with thousands of treasure chests and your player owns a treasure chest detection device which reveals all treasure chests within 1km of the player's location. One way to figure out which treasure chests the player can detect would be to compute all the distances between the player and the treasure chests.

```clojure
; thousands of treasure chests represented by lat/long 
(def treasure-chests [{:latitude 48.2033369 :longitude 16.3564279}, {:latitude 48.2048528 :longitude 16.3650968}, …])
; the current location of our player (Museumsquartier)
(def player-location {:latitude 48.2033369 :longitude 16.3564279})

; a predicate function that tells us if a treasure chest is within 1km of our player
(defn detectable? [player-location treasure-chest]
  (<= (haversine/haversine player-location treasure-chest) 1.0)

; go through all treasure-chests and select all that are within 1km (detectable)
(filter (partial detectable? player-location) treasure-chests)
```

## Further reading

https://en.wikipedia.org/wiki/Haversine_formula
http://janmatuschek.de/LatitudeLongitudeBoundingCoordinates
https://en.wikipedia.org/wiki/Minimum_bounding_rectangle