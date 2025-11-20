cmake_minimum_required(VERSION 3.26)
project(TP2_IIA C)

set(CMAKE_C_STANDARD 11)

include_directories(TP2_IIA)

add_executable(TP2_IIA
        TP2_IIA/algoritmo.c
        TP2_IIA/algoritmo.h
        TP2_IIA/funcao.c
        TP2_IIA/funcao.h
        TP2_IIA/main.c
        TP2_IIA/utils.c
        TP2_IIA/utils.h)
