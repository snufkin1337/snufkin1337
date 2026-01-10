```cpp
class AboutMe {
public:
    std::string GetName() {
        return "Sinner";
    }

    std::vector<std::string> GetCodingLanguages() {
        return { 
            "C++",
            "C",
            "Javascript",
            "Lua"
        };
    }

    std::vector<std::string> GetSkills() {
        return { 
            "Git",
            "Linux",
            "Reverse Engineering"
        };
    }
};

inline std::unique_ptr<AboutMe> g_AboutMe = std::make_unique<AboutMe>();
```
