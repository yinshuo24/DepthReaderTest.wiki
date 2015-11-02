#DepthReaderTest Wiki
##Description
  This project can load both google lens blur file and xdm file. The program firstly load in the depth file and then extract pixel data of the reference image and depth image, which are contained in the depth file. We use two ways to extract pixel data. One is using canvas object, the other is decoding the jpeg file format. You can see the rgba of a single pixel by moving mouse over it.

##libraries
#####depthreader.js
third party's library https://github.com/DavisReef/depth-reader-js<br>
This is the loader. It loads and parses the depth image, either google lens blur file or xdm file. The data uri extracted from this loader is encoded in base64 foramt.
#####decoder.js
third party's library https://github.com/eugeneware/jpeg-js<br>
It decodes a jpeg file. It receives a Uint8Array containing jpeg data and returns a Uint8Array that is decoede. I changed it a little so that it can run on browser
#####utils.js
extract the rgba of a specific pixel using two methods. register the mouse move event listener.

##Things to improve
the second method can only deal with jpeg format. the demo.html won't work if the depth or reference image is in png format.
