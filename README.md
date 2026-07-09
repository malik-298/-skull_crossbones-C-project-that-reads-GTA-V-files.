#include <iostream>
#include <filesystem>

namespace fs = std::filesystem;

int main()
{
    std::string path = "D:\\Games\\Grand Theft Auto V";

    if (!fs::exists(path))
    {
        std::cout << "Folder not found!\n";
        return 0;
    }

    for (const auto& entry : fs::recursive_directory_iterator(path))
    {
        if (entry.is_regular_file())
        {
            std::cout << entry.path().string()
                      << " | "
                      << fs::file_size(entry.path())
                      << " bytes\n";
        }
    }

    return 0;
}
