# Emscripten

## Build

```
mkdir build
cd build
emcmake cmake ..
emmake make
```

## Link

```
emcc -O3 -flto -fno-rtti -fno-exceptions *.o support/*.o -o index.html -sUSE_SDL=3 -sASYNCIFY -sASYNCIFY_IGNORE_INDIRECT -sASYNCIFY_ONLY=@../../../../funcs.txt --sENVIRONMENT=web --preload-file ../../../../CandyCrisisResources/@CandyCrisisResources/ --closure 1 -sEXPORTED_RUNTIME_METHODS=['allocate','ALLOC_NORMAL']
```
