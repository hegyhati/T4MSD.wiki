## Build process in terminal
`g++ -c main.cpp` compile main.cpp

`g++ -c second.cpp` compile second.cpp

`g++ -o bin main.o second.o` link main.o and second.o

## Simple Makefile
`all: main.o second.o<br/>
         g++ -o bin main.o second.o

main.o: main.cpp<br/>
         g++ -c main.cpp`
	
`second.o: second.o`

`         g++ -c second.cpp`
Format:

target: dependencies

\<TAB\> command

### Variables in Makefile
<pre>
alma
    körte
</pre>
`OBJS=main.o second.o`<br/>
`CXXFLAGS = -g`<br/>

`all: $(OBJS)`<br/>
`         g++ -o demo $(OBJS)`<br/>

`main.o: main.cpp`<br/>
`         g++ -c main.cpp $(CXXFLAGS)`<br/>
	
`second.o: second.cpp`<br/>
`         g++ -c second.cpp $(CXXFLAGS)`<br/>
	
`clean:`<br/>
`         rm -f *.o `<br/>