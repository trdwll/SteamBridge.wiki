Blueprint
![Blueprint for getting friends list](https://files.trdwll.net/2021/01/get_steam_friends_list.png)

C++
```cpp
static void GetSteamFriendsList(TArray<FString>& OutFriendsList)
{
	if (USteamFriends* const Friends = USteamFriends::GetSteamFriends())
	{
		const TArray<ESteamFriendFlags> Flags = { ESteamFriendFlags::Immediate };
		const int32 FriendCount = Friends->GetFriendCount(Flags);

		for (int32 i = 0; i < FriendCount; i++)
		{
			const FString FriendName = Friends->GetFriendPersonaName(Friends->GetFriendByIndex(i, Flags));
			OutFriendsList.Add(FriendName);

			if (GEngine)
			{
				GEngine->AddOnScreenDebugMessage(-1, 5.0f, FColor::Turquoise, "Name: " + FriendName);
			}
		}
	}
}
```


![Showing Friends List](https://files.trdwll.net/2021/01/steam_friends_list.png)