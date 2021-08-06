## Explaining the concepts used in the code
This can be used for our final report if you find it relevant. 

### Stripping white space
```cpp
line.erase( remove(line.begin(),line.end(),' '), line.end() ); //stripping whitespace, oh yea, but has nothing to do with strippers
```
The reason why I did that is because some people when they type in stuff, they will accidentally press the space bar multiple times to trigger me.
So I removed all the spacing.

