#DepthReaderTest Wiki
##Description
  This project can load both google lens blur file and xdm file. The program firstly load in the depth file and then extract pixel data of the reference image and depth image, which are contained in the depth file. We use two ways to extract pixel data. One is using canvas object, the other is decoding the jpeg file format. You can see the rgba of a single pixel by moving mouse over it.

##libraries
#####depthreader.js
This is the loader. It loads and parses the depth image, either google lens blur file or xdm file. The data uri extracted from this loader is encoded in base64 foramt.
#####decoder.js
It decodes a jpeg file. It receives a Uint8Array containing jpeg data and returns a Uint8Array that is decoede.
#####utils.js
extract the rgba of a specific pixel using two methods. register the mouse move event listener.
