To start using the functionality of Acryl, you'll have to create a class which inherits publicy from `Acryl::AcrylGame`.
Make sure `engine/acryl.h` is included.

```c++
//TestGame.h
#include <engine/acryl.h>

class TestGame : public Acryl::AcrylGame {
private:

public:
    TestGame();

    void update() override;
};
```

```c++
//TestGame.cpp
#include "testgame.h"

TestGame::TestGame() : AcrylGame("Testgame", 900, 600) {
    start();
}

void TestGame::update() {

}
```

