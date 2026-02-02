# Edge-Detection-from-Scratch-using-Sobel-X-and-Y-Laplacian
This project implements classical edge detection algorithms from scratch, without using built-in OpenCV or skimage edge detectors. The goal is to deeply understand how convolution, gradients, and normalization work internally
I don't want to explain what i felt during performing this but i will try to explain you the maths 
intial we have the sobel x and sobel y kernels and we do the hadhamardh dot produt not matrix multiplication element wise multiplication and then add the numbers of it we get one value then move one stride to wards right again util we reach the last column of the image to that and not the values then again
come back and move one stride (one row down) and in the same mmove forward until reach to the last column of the image and not down all the values and the output shape got changed from intial to the output it was calucalated by the 
output_heigh=[height_image-kernel shape+2*padding]/stride+1
same for the widht but replace the hieht widht of the image
and same way with the original image find out the output with respect to the solbe y and aftter getting we have to find the magnitude of gx and gy element wise 
why to do the magnitude?
The magnitude to make the edges info more strong for example
gx and gy are the gradients
(gx,gy) =(0,120) here the horizontal info was strong by doing magnitude it was even same and (120,0) and vertical info or edge strong but 
one more case (120,40) here the both or at different intensity we dont know at which point the edges are strong so we do the magnitude and we get some value and we do it normalize
final output=255*(magnitude of each element/max magnitude of matrix)
and laplacian is almost same but it was second order derivative where as sobel x and sobek y are first order derivative.laplacian shows edges in all directions simultaneously
here the final output is =255*(laplacian value/max(|l|)) 
why mods ?
here in the laplacian we get the negative values so we the mods
