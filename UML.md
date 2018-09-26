Welcome to the RogueLikeShooting wiki!
```uml
@startuml RogueLike
scale 0.7

namespace RogueLike.Matsumoto {

	class PlayerCore {

	}

	namespace Charactor {

		abstract Charactor {

		}

		class CharactorParameter <<struct>> {
			
		}

		class PlayerInput {

		}

		class PlayerMover {

		}

		class EnemyCore {

		}

		Charactor <|-- EnemyCore
		Charactor *-- CharactorParameter

		interface IEnemyAI {

		}

		namespace EnemyAI {

			class EnemyAIAttacker {

			}

			class EnemyAIShooter {

			}
		}

		IEnemyAI <|.. RogueLike.Matsumoto.Charactor.EnemyAI.EnemyAIAttacker
		IEnemyAI <|.. RogueLike.Matsumoto.Charactor.EnemyAI.EnemyAIShooter

		EnemyCore *-- IEnemyAI
	}

	RogueLike.Matsumoto.Charactor.Charactor <|-- PlayerCore
	PlayerCore <-- RogueLike.Matsumoto.Charactor.PlayerInput
	PlayerCore <-- RogueLike.Matsumoto.Charactor.PlayerMover

	namespace GameManagers {

		enum GameState {

		}

		class SingletonMonoBehavior {

		}

		class MainGameManager {

		}

		class AudioManager {

		}

		class ParticleManager {

		}

		class UIManager {

		}

		class ObjectPooler {

		}

		SingletonMonoBehavior <|-- MainGameManager
		SingletonMonoBehavior <|-- AudioManager
		SingletonMonoBehavior <|-- ParticleManager
		SingletonMonoBehavior <|-- UIManager

		ObjectPooler <-- AudioManager
		
	}

	interface IAttacker {

	}

	namespace Attack {
		
		class CharactorAttacker <<struct>> {

		}

		class NonCharactorAttacker <<struct>> {

		}

	}

	IAttacker <|.. RogueLike.Matsumoto.Attack.CharactorAttacker
	IAttacker <|.. RogueLike.Matsumoto.Attack.NonCharactorAttacker

}

namespace RogueLike.Katano {

	class LevelGenerator {

	}

}

namespace RogueLike.Chikazawa {

	interface IInputEventProvider {
	
	}

	namespace InputEventProvider {

		class InputConfigData <<struct>> {

		}

		class AllInputProvider {

		}

		class PlayerInputProvider {

		}

		class DebugInputProvider {

		}

		class InputKeyboard {

		}

		class InputController {

		}

		PlayerInputProvider *-- InputConfigData
		InputKeyboard <-- PlayerInputProvider
		InputController <-- PlayerInputProvider
	}

	IInputEventProvider <|.. RogueLike.Chikazawa.InputEventProvider.AllInputProvider
	IInputEventProvider <|.. RogueLike.Chikazawa.InputEventProvider.PlayerInputProvider
	IInputEventProvider <|.. RogueLike.Chikazawa.InputEventProvider.DebugInputProvider
}

namespace RogueLike.Nishiwaki {

	interface IItem {

	}

	namespace Item {

		class Trap {

		}

		interface IWeapon {

		}

		class WeaponRanged {

		}

		class WeaponMelee {

		}

		IWeapon <|.. WeaponRanged
		IWeapon <|.. WeaponMelee

	}

	IItem <|.. RogueLike.Nishiwaki.Item.Trap
	IItem <|.. RogueLike.Nishiwaki.Item.IWeapon

	interface IBullet {

	}

	namespace Bullet {

		class BulletObjectProvider {

		}

		class BulletObject {

		}

		abstract Bullet {

		}

		class BulletProjectile {

		}

		class BulletLezer {

		}

		class BulletParameter <<struct>> {

		}

		
		Bullet *-- BulletParameter
		Bullet <|-- BulletProjectile
		Bullet <|-- BulletLezer

		Bullet <-- BulletObject
		BulletObject <-- BulletObjectProvider

	}

	IBullet <|.. RogueLike.Nishiwaki.Bullet.Bullet

}

namespace RogueLike.Takahashi { 

}

RogueLike.Matsumoto.Charactor.Charactor <-down- RogueLike.Katano.LevelGenerator
RogueLike.Nishiwaki.IItem <-- RogueLike.Katano.LevelGenerator

RogueLike.Matsumoto.IAttacker <-down- RogueLike.Nishiwaki.Item.IWeapon
RogueLike.Matsumoto.IAttacker <-down- RogueLike.Nishiwaki.Item.Trap
RogueLike.Nishiwaki.Item.WeaponRanged *-- RogueLike.Nishiwaki.IBullet

RogueLike.Matsumoto.GameManagers.ObjectPooler <-down- RogueLike.Nishiwaki.Bullet.BulletObjectProvider

RogueLike.Matsumoto.Charactor.PlayerInput <-up- RogueLike.Chikazawa.IInputEventProvider

@enduml
```