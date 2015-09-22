#ifndef __SCENE_WELCOME_HPP_
#define __SCENE_WELCOME_HPP_

#include "../AppInclude.h"
#include "../Task/Move.hpp"
#include "../Task/SpartanAnim.hpp"

class SceneWelcome : public IScene
{
	virtual void Create()
	{
		CreateDemoTile();
		CreateSpartan();
	}

	void CreateDemoTile()
	{
		size2s size;
		size.data()[0] = 27;
		size.data()[1] = 15;

		for (int i = 0; i < size.data()[0]; ++i)
		{
			for (int j = 0; j < size.data()[1]; ++j)
			{
				WonderPtr<EntityImage> tile = CreateElement<EntityImage>();
				tile->LoadImage("Resource/DemoTileGreen.png");
				tile->pivot = point2f(0.0f, 72.0f);
				tile->position = point2f(72.0f * i, 72.0f * j);
				AddEntity(tile);
			}
		}
	}

	WonderPtr<EntityImageAtlas> spartan;

	void CreateSpartan()
	{
		spartan = CreateElement<EntityImageAtlas>();
		spartan->LoadImage("Resource/Character/Spartans.png");
		spartan->LoadJsonDataFormat("Resource/Character/Spartans.json");
		spartan->pivot = point2f(0.0f, 0.0f);
		spartan->position = point2f(300.0f, 300.0f);

		WonderPtr<SpartanAnim> anim = CreateElement<SpartanAnim>();
		spartan->BindTask(anim);
		WonderPtr<Move> move = CreateElement<Move>();
		move->spartanAnim = anim;
		spartan->BindTask(move);

		AddEntity(spartan);
	}

	virtual void Destroy() { }

	virtual void Start() { }

	virtual void Stop() { }

	virtual void Resume() { }

	virtual void Pause() { }

};


#endif // __SCENE_MAIN_MENU_H__