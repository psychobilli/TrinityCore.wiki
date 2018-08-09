The changes in this branch were intended to correct a bug which caused certain player pets to despawn after a teleport in some situations.  Initial observations suggested the usage of the TELE_TO_NOT_UNSUMMON_PET under Player::TeleportTo only blocked pets from being resummoned and served no practical purpose.  The application appears to validate pets appropriately without the use of the Enum.

After looking for additional cases which might be impacted I found two usages which I was unable to test properly, although I suspect the TELE_TO_NOT_UNSUMMON_PET check functionally dead.  I listed those two use cases as "Low Risk" issues which may arise if the enumeration is deleted.

After this consideration I restored the original TELE_TO_NOT_UNSUMMON_PET on the bitmask and removed the enum from the calling method.

Test cases which were ignored:
* Pets are unsummoned when mounting, however this is not done though Unit::NearTeleportTo or Player::TeleportTo
* Pets are unsummoned when entering vehicles which also not done through Unit::NearTeleportTo or Player::TeleportTo
* Pets are unsummoned when using a flightpath which is not done through Unit::NearTeleportTo or Player::TeleportTo
* Teleporting from a different continent, such as Eastern Kingdoms to Kalimdor, does not test the enumeration in any case

Low risk issues:
* Some creatures may use Unit::NearTeleportTo, but if a player is targeted it enters the same methods as player spells, which have been thoroughly tested.  If the creature is targeted the code flows to a different method.
* * Tested with Rend Blackhand in UBRS.  Player.cpp is never accessed.
* Some game objects will access the Player::TeleportTo method and set the TELE_TO_NOT_UNSUMMON_PET bit.  I was unable to find a game object which fired this code and I can't think of a case which would work differently from teleporting a player through other means.
* Transports will also set TELE_TO_NOT_UNSUMMON_PET, although this doesn't appear to prevent pets from being resummoned on the Zep from Gromgol to Undercity.  I expected this to incorrectly prevent permanent pets from being resummoned.  It's possible I didn't dismount in time for the pet to register as "in world" before the teleport.  If someone ever gets pets to move with a transport this will be easier to test.

The tests used 3 different compiled servers.  All servers ran against the same database.
* TC Build - The base commit where the bug was present, compiled from c48a596c66c075c876c860a7d5c036d033de0b9d "Core/Spells: added a helper to reset proc cooldowns"
* Deleted Condition - deletes the bitmap check in Player::TeleportTo which checks the TELE_TO_NOT_UNSUMMON_PET enumeration.  This would prevent any usage of this enumeration from working when calling this method.
* Deleted Unit Enum - removes the enumeration from the calling method, Unit::NearTeleportTo, preventing the condition check from firing for cases using the Unit class, but not blocking usage for other source methods.

All characters used in testing were non-GM accounts.  A GM was online to reset cooldowns and teleport characters to set up tests.

Character 1:
* Class: Warlock
* Pet: Imp
* Pet Type: Permanent
* Expected result: Pet should remain available to the Warlock until player/pet death or if the pet falls out of range of the Warlock. Most teleports should teleport the pet as well.

Test Condition 1: Hearth from Borean Tundra to Dalaran (Long range, same Map Id)
* Results: 
* * TC Build - Pet fails to teleport. FAIL
* * Deleted Condition - Pet correctly teleports. PASS
* * Deleted Unit Enum - Pet correctly teleports. PASS
	
Test Condition 2: Hearth to Dalaran from outside the Inn.  Inn Keeper is in view. (Short range, same Map Id)
* Results
* * TC Build - Pet is not unsummoned, follows owner. PASS
* * Deleted Condition - Pet is not unsummoned, follows owner. PASS
* * Deleted Unit Enum - Pet is not unsummoned, follows owner. PASS

Test Condition 3: Use Portal to Dalaran in Borean Tundra (Long range, same Map Id)
* Results
* * TC Build - Pet fails to teleport. FAIL
* * Deleted Condition - Pet correctly teleports. PASS
* * Deleted Unit Enum - Pet correctly teleports. PASS
	
Test Condition 4: Use Portal to Dalaran near the fountain in the center of Dalaran (Short range, same Map Id)
* Results
* * TC Build - Pet is not unsummoned, follows owner. PASS
* * Deleted Condition - Pet is not unsummoned, follows owner. PASS
* * Deleted Unit Enum - Pet is not unsummoned, follows owner. PASS
	
Character 2:
* Class: Mage
* Pet: Water Elemental
* Pet Type: Temporary
* Expected result: The pet should remain available to the Mage until it's spawn time runs out, Player/Pet death, or if the pet falls out of range of the Mage.  Most teleports will not teleport the pet as well.  Interestingly, long range teleports would cause the pet to remain at the Mage's original position rather than cause it to despawn.
	
Test Condition 1: Hearth from Borean Tundra to Dalaran (Long range, same Map Id)
* Results: 
* * TC Build - Pet is correctly removed. PASS
* * Deleted Condition - Pet is correctly removed. PASS
* * Deleted Unit Enum - Pet is correctly removed. PASS
	
Test Condition 2: Hearth to Dalaran from outside the Inn.  Inn Keeper is in view. (Short range, same Map Id)
* Results:
* * TC Build - Pet is not unsummoned, follows owner. PASS
* * Deleted Condition - Pet is not unsummoned, follows owner. PASS
* * Deleted Unit Enum - Pet is not unsummoned, follows owner. PASS
	
Test Condition 3: Mage Teleport to Dalaran from Borean Tundra. (Long range, same Map Id)
* Results: 
* * TC Build - Pet is correctly removed. PASS
* * Deleted Condition - Pet is correctly removed. PASS
* * Deleted Unit Enum - Pet is correctly removed. PASS
	
Test Condition 4: Mage Teleport from the fountain in the center of Dalaran (Short range, same Map Id)
* Results: 
* * TC Build - Pet is not unsummoned, follows owner. PASS
* * Deleted Condition - Pet is not unsummoned, follows owner. PASS
* * Deleted Unit Enum - Pet is not unsummoned, follows owner. PASS
	
Test Condition 5: Use Portal to Dalaran in Borean Tundra (Long range, same Map Id)
* Results: 
* * TC Build - Pet is correctly removed. PASS
* * Deleted Condition - Pet is correctly removed. PASS
* * Deleted Unit Enum - Pet is correctly removed. PASS
	
Test Condition 6: Use Portal to Dalaran near the fountain in the center of Dalaran (Short range, same Map Id)
* Results: 
* * TC Build - Pet is not unsummoned, follows owner. PASS
* * Deleted Condition - Pet is not unsummoned, follows owner. PASS
* * Deleted Unit Enum - Pet is not unsummoned, follows owner. PASS
	
Test Condition 7: Use Mage Blink (Short range, same Map Id)
* Results: 
* * TC Build - Pet is not unsummoned, follows owner. PASS
* * Deleted Condition - Pet is not unsummoned, follows owner. PASS
* * Deleted Unit Enum - Pet is not unsummoned, follows owner. PASS
	
Character 3:
* Class: Death Knight
* Pet: Ghoul with Master of Ghouls talent and Army of the Dead
* Pet Type: Both Permanent and Temporary
* Expected result: The single ghoul pet should behave like any permanent pet and follow the test results of the Warlock's Imp.  The Army of the Dead ghouls should behave like temporary pets and follow the test results of the Mage's Water Elemental.
Test Condition 1: Hearth from Borean Tundra to Dalaran (Long range, same Map Id)
* Results:
* * TC Build - No Pets teleport. FAIL
* * Deleted Condition - Permanent pet teleports, temporary pets do not. PASS
* * Deleted Unit Enum - Permanent pet teleports, temporary pets do not. PASS
	
Test Condition 2: Hearth to Dalaran from outside the Inn.  Inn Keeper is in view. (Short range, same Map Id)
* Results:
* * TC Build - No Pets unsummoned, all follow owner. PASS
* * Deleted Condition - No Pets unsummoned, all follow owner. PASS
* * Deleted Unit Enum - No Pets unsummoned, all follow owner. PASS