# Learning

Class for network learning is LNetwork.

First you need to create this object. There are three option:
1. Manually set up weights
2. Read previus network from disc
3. Use special constructor

1. I described in [Symulation page](https://github.com/TakMashido/Neural-network/wiki/Symulation)
    The only change is using new LNetwork() constructor and next invocing setWeights(float[][][] weights) method.
    Remember to set up function with setFunction(Function function) method.
2. Also described in [Symulation page](https://github.com/TakMashido/Neural-network/wiki/Symulation)
    but instead of FileS.readNetwork(String fileName) use FileL.readNetwork(String fileName)
3. There is constructor creating "blank"(with random weights) network with given layers size, input numer and function:
    public LNetwork(int inputsNumber,int[] layersSize, Function function)

## Sample code:
I skiped class and method declaration lines

### 1.
String fileName="yourNetwork";
LNetwork network=FileL.readNetwork(fileName); //Load your network from disc

### 2.

int inputNumber=2;
float[][][] weights=new float[1][2][2];float[0][0][0]=1;
float[0][0][1]=2;
float[0][1][0]=3;
float[0][1][1]=4;

Function fuction=new Linear();
LNetwork network=new LNetwork();

network.setWeights(weights);
network.setFunction(function);

### 3.