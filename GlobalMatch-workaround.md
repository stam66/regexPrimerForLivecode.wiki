## GlobalMatch(pSource, pRegex)
The following function emulates the global match modifier `/g` in PHP/javascript regex, where by default every single match is reported, while in PCRE regex only the first match is reported.

Additionally, matchText() requires capture groups and doesn't report matches, just capture groups within the matches. According to the Dictionary, both matchText() and matchChunk() report the same values, only matchTex() returns the captured group, where as matchChunk() reports the start and end char number of the captured group.

The javascript `\g` functionality can be emulated with the function below, which takes the source text and regex as parameters and returns an array with the value of each captured group, its start char and its end char number.

***Note: at present this only works with a single capture group regex***
```
function globalMatch pSource, pRegex
    local tMatchesA, tVarCount, tVar1, tVar2, tSource, tTemp
    -- count occurences
    put replaceText(pSource, pRegex, "regexMatch" & return) into tTemp
    filter lines of tTemp with "*regexMatch"
    put the number of lines of tTemp into tVarCount
    
    -- get occurences by locating offsets with matchChunk(), loop to store values and delete occurence in copy of source.
    put pSource into tSource
    repeat with x = 1 to tVarCount
        if matchChunk(tSource, pRegex , tVar1, tVar2) then
            put char tVar1 to tVar2 of tSource into tMatchesA[x]["value"]
            put tVar1 into tMatchesA[x]["start"]
            put tVar2 into tMatchesA[x]["end"]
            delete char tVar1 to tVar2 of tSource
        end if
    end repeat
    return tMatchesA
end globalMatch
```