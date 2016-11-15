# encode and decode

## public.h
includes the define and value of BASE(\S*)[256]

## encode
encode strings by a method used by NEIE
### usage
    encode <text> ...

### functions
#### std::string& trim(std::string &)
remove the beginning and ending space of the string
#### int EnCodeHandle(const std::string&, std::string&)
encode a 16-length string
#### int EnCode(const std::string&, std::string&)
encode string

---

## decode
decode strings by a method used by NEIE
### usage
    decode <text> ...

### functions
#### std::string& remove_space(std::string&)
remove the space in the string
#### int DeCodeHandle(const std::string&, std::string&)
decode a 32-length string
#### int Decode(const std::string&, std::string&)
decode string