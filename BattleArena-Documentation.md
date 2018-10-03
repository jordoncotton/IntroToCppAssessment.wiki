# Battle Arena Documentation

 Jordon Cotton

 s188044

 Introduction to C++

 Prog101

## I. Requirements Documentation

**1**. Description of problem

  **Name**: Battle Arena Game
  
  **Problem statement**:

- Design a solution that takes in stack classes to create two heroes Battling against one another.
  
  **Problem Specification**:

- The first hero from team 1 attacks a randomly selected member from team 2
  The strength of the attack is a random value between the minimum and maximum attack value.
  - A message similar to the following is displayed:
  “Iron Man attacks Captain America with Unibeam and inflicts 18 damage”
  (replacing the hero and attack names with the appropriate values).
- The health of the defending hero is decreased by the appropriate amount.
  - The first hero from team 2 attacks a randomly selected member from team 1.
- Attack strength and output message are handled in the same way.
- The remaining heroes from each team then alternate. I.e., hero 2 from team 1, then hero 2 from team 2, then hero 3 from team 1, and so on.
- If any hero dies during an attack, a message to this effect is written to the console.
- When all heroes have finished attacking, each team array is sorted. Heroes are arranged in the array in descending order according to health.
- If all heroes in a team have died, a ‘Game Over’ message is written to the console. This message will say which team has won.
- The game is paused until the user presses ‘enter’.
- If the game is not over, the loop begins again.
  
## 1.1 Input Information

- N/A

## 1.3 Output Information

- The output will have two heros from a movie fight each other and will output there health, power and the heros name all at once and will come out with someone dead and a winner.

## 1.4 User Interface Information

- The only source of interaction the user needs to do is just press continue to restart and debug again to see who will win next.

![User Interface gif](https://media.giphy.com/media/238t2sv5JBDdNQFxuM/giphy.gif)

## Design Documentation

### **1**.  System Architecture Description

![alt text](https://media.giphy.com/media/27IQDNMkXVrPUfygYf/giphy.gif)

### **2**. Information about the objects

#### *Class Information*

- **Name**: Hero

  - **Description**: Takes in data for both "Heroes" and allows them to battle.

  - **Base Class**: N/A

## Class Attributes

**Name**: mHealth

- **Description**: Allows the heros to be leveled evenly out from start (fighting and having 100 HP) and having the ability to win or lose.

  - **Type**: int

  - **Range of Acceptable Values**: int values

**Name**: mPower

- **Description**: Allows the hero to generate a ability, randomly to do certain amounts of damage to the other hero.

  - **Type**: int

  - **Range of Acceptable Values**: int values

**Name**: mName

- **Description**: The Heros name.

  - **Type**: const char

  - **Range of Acceptable Values**: char values

## Class Operations

**Prototype**: Fight(Hero&): void

- **Description**: Allows the Hero to be assigned to another hero to fight the opponent "hero" and then will call the "TakeDamage" function.

  - **Pre-conditions**: Two Heros are alive and will be entitled to the Fight and Battle function.

  - **Post-conditions**: Both heros will Fight until either one is no longer alive.

  - **Visibility**: Public

**Prototype**: TakeDamage(int): void

- **Description**: Takes away one heros HP from the int value of power.

  - **Pre-conditions**: Two Heros are alive and will be entitled to the Fight and Battle function.

  - **Post-conditions**: The Heros HP will lessen by the power value

  - **Visibility**: Public

  - **Name**: Stack

  - **Description**: Chooses a stack to carry the fighters in and puts them in a winner & loser spot.

  - **Base Class**: NA

## Class Attribute

**Name**: mData[20];

- **Description**: Stack Array that carries the Heros

  - **Type**: Hero*

  - **Range of Acceptable Values**: Both Heros

**Name**: mCount

- **Description**: To keep trace of the current place in the array

  - **Type**: int

  - **Range of Acceptable Values**: int values from 0 to 20
  
## Class Operation

**Prototype**: Stack()

- **Description**: A function to position mCount to 0

  - **Pre-Conditions**: New case of Stack is being designed

  - **Post-Conditions**: New Stack is designed, with mCount positioned to 0

  - **Visibility**: Public

**Prototype**: bool Pop();

- **Description**: Removes the top of the Stack and lessens mCount

  - **Pre-Conditions**: Stack is in and calls the function

  - **Post-Conditions**: Remove the Hero at the top of the stack, lessen mCount

  - **Visibility**: Public

**Prototype**: bool Push(Hero* h)

- **Description**: Pushes a certain Hero to the top of the Stack calling the function

  - **Pre-Conditions**: A Hero and a Stack is in.

  - **Post-Conditions**: A certain hero is on top of the stack

  - **Visibility**: Public

**Name**: Game

   **Prototype**: Battle (Hero&, Hero&): Hero

- **Description**: Designs a stack to carry the fighters on both sides including the winner & loser spot.
  - **Base Class**: NA

  - **Type**: Hero

  - **Pre-Conditions**: Two Heroes exist

  - **Post-Conditions**: New Resolution is created, storing winner and loser

  - **Visibility**: Public

# III. Source Code

### Stack.cpp
```cpp

#include "Stack.h"
/*Wraps Isempty to it only want to return the hero
if it's not empty. Also this will be returning by putting
hero on the top function.*/
Hero& Stack::top()
{
	
		return mData[mCount -1];
	
}

/*If the stack is empty we can't remove anything otherwise
we have removed that one thing that was on top.*/
bool Stack::pop()
{
	
	{
		mCount = mCount - 1;
		return true;
	}
	return false;
}

/*Will allow the console to push poopoo on to the stack
and then add a hero to mData.*/
bool Stack::push(Hero* IronMan)
{
	if (IsEmpty())
	{

		mData[mCount++] = *IronMan;
		return true;
	}
	return false;
}
/*If the stack is empty then it will return counting as
zero if not it will return false.*/
bool Stack::IsEmpty()
{
	return (mCount == 0);
}
/*If the stack is full then it will return counting 20 if not
it will return false.*/
bool Stack::IsFull()
{
	return mCount == 20;
	return false;
}
```

### Stack.h
```cpp

#pragma once
#include "Hero.h"
/*This class will allow me to pop a player off the stack to win lose or fight,
put a hero on top as a winner or loser, push a hero to fight, win or lose and
count the random numbers of health and power in the hero.h.*/
class Stack
{
private:
	Hero mData[20];
	int mCount;

public:
	Stack()
	{
		mCount = 0;
	}
	Hero& top();
	bool pop();
	bool push(Hero*);
	bool IsEmpty();
	bool IsFull();
};
```

### Hero.cpp
```cpp

#include "Hero.h"

/*Hero will fight and takedamage with power doing the attack
and making the hero lose health after taking damage.*/
void Hero::Fight(Hero&hero)
{
	hero.TakeDamage(mPower);
}

/*Will allow the console to keep the heros name constant
and print there health && power to console. Print*/
void Hero::HeroInfo()
{
	GetHealth();
	GetPower();
}

/*If the hero is alive there health and power
will be greater than zero returning true.*/
bool Hero::IsAlive()
{
	if (mHealth > 0)
	{
		return true;
	}
	return false;
	
}

/*The hero will take a certain amount of
damage giving the hero a certain amount(random number)
of health and power.*/
void Hero::TakeDamage(int amount)
{
	mHealth -= amount;
}

/*The hero will get there health also where a random
number will generate returning the health of the hero after the
attacks and will generate a random number.*/
int Hero::GetHealth()
{
	return mHealth;
}

/*Where the hero will get there power to attack and have strength
and return the power of the hero and will generate a random number.*/
int Hero::GetPower()
{
	return mPower;
}
/*This will allow me to Print out the heros health and power
letting the player know how much health and power that hero
has left.*/
void Hero::PrintInfo()
{
	std::cout << "His health is: " << GetHealth() << std::endl;
	std::cout << "His power is: " << GetPower() << std::endl;
}

const char* Hero::GetName()
{
	return mName;
}

Hero::Hero(const char* Name)
{
	mHealth = 100;
	mPower = rand() % 20 + 1;
	mName = Name;
}

Hero::Hero()
{
	mHealth = 100;
	mPower = rand() % 20 + 1;
}
```

### Hero.h
```cpp

#pragma once
#include <iostream>
#include <cstdlib>
#include <ctime>
/*This class hero will allow me to give the hero there health and
power and a name. Allowing me to also have them fight, takedamage and
print there info out in Hero.cpp (line 58) and main.cpp.*/
class Hero
{
private:
	int mHealth;
	int mPower;
	const char *mName;
	
public:
	void Fight(Hero&);
	void HeroInfo();
	bool IsAlive();
	void TakeDamage(int);
	int GetHealth();
	int GetPower();
	void PrintInfo();
	const char* GetName();
	Hero(const char*);
	Hero();
};
```

### Game.cpp
```cpp

#include "Game.h"
/*Two heros are placed into battle and are referenced
to each other ti fight and print aout there health after
they have fought.*/
Hero Game::Battle(Hero&hc1, Hero&hb2)
{
	while (hc1.IsAlive() && hb2.IsAlive())
	{
		std::cout << "IronMan has " << hc1.GetHealth() << "Health" << std::endl;

		std::cout << "CapTain DOODOO has " << hb2.GetHealth() << "Health" << std::endl;

		hc1.Fight(hb2);

		hb2.Fight(hc1);
	}

	/*Will tell if the first hero is alive
	returning that hero for the player to use.*/
	if (hc1.IsAlive())
	{
		std::cout << "IronMan Won!" << std::endl;
		return hc1;
	}

	/*Else the hero is dead!*/
	else
	{
		std::cout << "Hero is dead!" << std::endl;
	}

	/*Will tell if the second hero is alive
	returning that hero for the player to use.*/
	if (hb2.IsAlive())
	{
		std::cout << "CapTain DOODOO Won!" << std::endl;
		return hb2;
	}

	/*Else the hero is dead!*/
	else
	{
		std::cout << "Hero is dead!" << std::endl;
	}
}
```

### Game.h
```cpp

#pragma once
#include "Stack.h"

class Game
{
public:
	Hero Battle(Hero&, Hero&);
};
```

### main.cpp
```cpp

#include "Game.h"
/*Main will check and test and allow me to print everything in cpp so everthing will
come out the way I want it too and able to fix whatever problem
I have.*/
int main()
{
	srand(time(NULL));
	
	Stack Marvels;
	Stack DCUniverse;

	Hero* hc1 = new Hero("IronMan");
	Hero* hb2 = new Hero("CapTain DOODOO");

	Marvels.push(hc1);
	DCUniverse.push(hb2);

	Game civilWar;
	civilWar.Battle(Marvels.top(), DCUniverse.top());


	system("pause");
}
```