cmake_minimum_required(VERSION 4.0)
project(PatronDecorator)

set(CMAKE_CXX_STANDARD 20)

add_executable(PatronDecorator main.cpp
        Bebida.h
        CafeSimple.h
        CafeSimple.cpp
        DecoradorBebida.cpp
        DecoradorBebida.h
        Leche.cpp
        Leche.h
        Chocolate.cpp
        Chocolate.h)
