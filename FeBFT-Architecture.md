In this page we will briefly describe the architecture of FeBFT as it stands to make the comprehension of the system easier. 

![febft-design](https://user-images.githubusercontent.com/4153112/200625031-0da0ae5b-8872-474c-a0dc-7e77412ea5f5.png)

As we can see from the image, FeBFT is highly modularized and divided into various independent threads which communicate with each other via the use of channels. 