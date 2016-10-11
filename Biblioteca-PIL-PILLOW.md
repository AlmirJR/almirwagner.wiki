#                                ------------------------------------------        <br>     
#                                -           ESCRITO EM PYTHON 3.4       -<br>
#                                ------------------------------------------<br>
<br>
 >>> from PIL import Image #Importar a biblioteca                                 <br>
 >>> im = Image.open("/home/exemplo.jpg") #Abrir a imagem                          <br>
 >>> im2 = im.rotate(45) #Rotacionar a imagem em 45 graus        <br>
 >>> im2.save("/home/exemploRotacionado.jpg") #Salvar imagem rotacionada<br>