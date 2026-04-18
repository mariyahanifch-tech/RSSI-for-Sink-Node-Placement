These datasets are about the link rssi of each sensor node. Eleven nodes, respectively located in head, chest, center waist, left arm, right arm, left hand, right hand, left leg, right leg, left foot, right foot of the body, were tested by nRF52832 chips in the process of walking. The test experiment lasted about one hour. And then, there are some important parameterts setting about the nRF52832: 
transmitted power: 0dBm
rssi sampling period: 20ms
Content
There are 11 files in the rssi zip. The file name is related to the data set inside, for example, the file name, rssi(head), means that the sink node is located at head, and the other nodes are sensor nodes. A file content includes 11 columns, about 180000+ rows. The contents of first column's last few rows are the average value, var value, standard deviation of dataset and other rows of this column are null. The contents of sencond to 11th column are the link rssi from related sensor node to sink node. The content of first row is the sink node.
There are eleven file as follow, because 11 node were placed at 11 different place in body. The datas of each file represent the rssi from sink node to the other 10 sensor nodes.
