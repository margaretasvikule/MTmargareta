# MTmargareta
<html>
  <head>
    <script src="https://aframe.io/releases/1.7.1/aframe.min.js"></script>
  </head>
  <body>
    <a-scene>
      
      <a-assets>
        <!-- Ievieto savu obj faila ceļu šeit -->
        <a-asset-item id="objekti" src="MTMARGO.obj"></a-asset-item>
      </a-assets>

      <!-- Tavs OBJ modelis -->
      <a-entity 
        obj-model="obj: #model"
        position="0 0 -4"
        scale="1 1 1"
        rotation="0 0 0">
      </a-entity>

      <a-sky color="#ECECEC"></a-sky>

    </a-scene>
  </body>
</html> 