# 26092025contadordeclick

<!DOCTYPE html>
<html lang="pr-BR">
<head>
  <meta charset="UTF-8">
  <title>Contador de Cliques</title>
<style>
  body { font-family: Arial, sans-serif; text-align: center; margin-top: 50px;}
  button{ padding: 10px 20px; font-size: 18px; cursor: pointer;}
  #contador { font-size: 24px; margin-top: 20px;}
  </style>
  </head>
  
  <body>
    <h1>contador de clique</h1>
    <button onclick="incrementar()">clique aqui</button>
    <p id="contador">0</p>
    
    <script>
      let numero =0;
      function incrementar() {
        numero++;
        document.getElementbyld("contador").innertext = numero   
      }
    </script>
  </body>
</html>
