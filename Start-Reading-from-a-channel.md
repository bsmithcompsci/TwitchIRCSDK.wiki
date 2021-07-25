First we need to establish a TwitchIRC Client. This client will allow us to communicate with the TwitchChat API.
```cpp
// File loading approach to enter in the oauth information.
TwitchIRC::TwitchIRC *twitchIRC = TwitchIRC::TwitchIRC::LoadFromFile("twitch.secret");

// Direct Approach to entering in the oauth information.
// Note: Username must be lowercase, and be exactly the same as the username that twitch displays.
// https://dev.twitch.tv/docs/irc/guide
TwitchIRC::TwitchIRC twitchIRC = TwitchIRC::TwitchIRC("Enter OAuth Token Here", "username");
```

After we initialize our TwitchIRC client, we want to setup some callbacks that the sdk can integrate with your code.
```cpp
// Our listening callback.
void HandleRecv(TwitchIRC::Message _message)
{
    printf("<#%s> %s : %s\n", _message.GetChannelID().c_str(), _message.GetAuthor().GetUsername().c_str(), _message.GetString().c_str());
}
```
```cpp
// Notifying twitchIRC of this callback.
// Note: `->` could be `.` depends on how the TwitchIRC class is initialized by value or by pointer.
twitchIRC->SetReceiveMessageCallback(HandleRecv);
```

Full Solution:
```cpp
#include "twitchirc.h"
#include <iostream>

void HandleRecv(TwitchIRC::Message _message)
{
    printf("<#%s> %s : %s\n", _message.GetChannelID().c_str(), _message.GetAuthor().GetUsername().c_str(), _message.GetString().c_str());
}

int main()
{

    TwitchIRC::TwitchIRC twitchIRC = TwitchIRC::TwitchIRC::LoadFromFile("twitch.secret");

    if (twitchIRC != nullptr)
    {
        twitchIRC->SetReceiveMessageCallback(HandleRecv);
    }

    return 0;
}
```