## Build process in terminal
`g++ -c main.cpp` compile main.cpp

`g++ -c second.cpp` compile second.cpp

`g++ -o bin main.o second.o` link main.o and second.o

## Simple Makefile
<pre>
all: main.o second.o
	g++ -o bin main.o second.o

main.o: main.cpp
	g++ -c main.cpp
	
second.o: second.cpp
	g++ -c second.cpp
	
clean:
	rm -f *.o 
</pre>
Format:
<pre>
target: dependencies

 TAB command
</pre>

### Variables in Makefile
<pre>
OBJS=main.o second.o
CXXFLAGS = -g

all: $(OBJS)
	g++ -o demo $(OBJS)

main.o: main.cpp
	g++ -c main.cpp $(CXXFLAGS)
	
second.o: second.cpp
	g++ -c second.cpp $(CXXFLAGS)
	
clean:
	rm -f *.o 
</pre>
Usage: `make` : builds first target (now: all)<br/>
`make clean` : executes the `clean` target

## Minimal qmake project file
demo.pro:
<pre>
TARGET = bin

SOURCES += main.cpp
SOURCES += second.cpp

HEADERS += foo.h
</pre>
usage: `qmake demo.pro` : Generates `Makefile`

## Advanced qmake project file
<pre>
TARGET = bin

SOURCES += main.cpp
SOURCES += second.cpp

HEADERS += foo.h

CONFIG += debug

QMAKE_CXXFLAGS += -O2

LIBS = -lm

win32 {
	message("Hello windows")
}

unix {
	message("Hello unix")
}
</pre>

## References
[An Introduction to Makefiles](https://www.gnu.org/software/make/manual/html_node/Introduction.html#Introduction) <br/>
[QMake: Getting Started](https://doc.qt.io/qt-5/qmake-tutorial.html) <br/>
[QMake: Creating Project Files](https://doc.qt.io/qt-5/qmake-project-files.html) <br/>
[QMake Test Functions](https://doc.qt.io/qt-5/qmake-test-function-reference.html) <br/>
[CMake Tutorial](https://cmake.org/cmake-tutorial/)