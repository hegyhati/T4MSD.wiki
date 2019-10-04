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
`OBJS=main.o second.o`
`CXXFLAGS = -g`

`all: $(OBJS)`
`         g++ -o demo $(OBJS)`

`main.o: main.cpp`
`         g++ -c main.cpp $(CXXFLAGS)`
	
`second.o: second.cpp`
`         g++ -c second.cpp $(CXXFLAGS)`
	
`clean:`
`         rm -f *.o `