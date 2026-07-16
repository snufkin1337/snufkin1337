```cpp
namespace coasy {

struct Profile {
    std::string name = "coasy";

    std::vector<std::string> languages{
        "C++",
        "C",
        "JavaScript",
        "Lua"
    };

    std::vector<std::string> interests{
        "Reverse Engineering",
        "Game Hacking",
        "Low-Level Programming",
        "UI/UX Design"
    };

    std::vector<std::string> tools{
        "Git",
        "Linux",
        "IDA Pro",
        "Ghidra",
        "x64dbg"
    };

    std::string status = "Always learning something new.";
};

inline const Profile profile{};

} // namespace coasy
```
