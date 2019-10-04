## Build process in terminal
`g++ -c main.cpp` compile main.cpp

`g++ -c second.cpp` compile second.cpp

`g++ -o bin main.o second.o` link main.o and second.o

## Simple Makefile
`all: main.o second.o`

	`g++ -o bin main.o second.o`

`main.o: main.cpp`

	`g++ -c main.cpp`
	
`second.o: second.o`

	`g++ -c second.cpp`
Format:

> target: dependencies

> <TAB> command
> fsfdsfds