Blueprint

![](https://files.trdwll.net/2021/01/xBNIqT.png)

C++
```cpp
static FString GetSteamPersonaName()
{
	if (USteamFriends* const Friends = USteamFriends::GetSteamFriends())
	{
		return Friends->GetPersonaName();
	}

	return "Unable to get Persona Name!";
}

static FSteamID GetSteamID()
{
	if (USteamUser* const User = USteamUser::GetSteamUser())
	{
		return User->GetSteamID();
	}

	return {};
}
```