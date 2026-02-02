```cpp
class AboutMe {
public:
    std::string GetName() {
        return "coasy";
    }

    std::vector<std::string> GetCodingLanguages() {
        return { 
            "C++",
            "C",
            "Javascript",
            "Lua"
        };
    }

    std::vector<std::string> GetPassions() {
        return {
            "Game Hacking",
            "Reverse Engineering",
            "UI/UX Design"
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

std::unique_ptr<AboutMe> g_AboutMe = std::make_unique<AboutMe>();
```
