Welcome to the RogueLikeShooting wiki!
```uml
@startuml RogueLike
namespace RogueLike.Matsumoto {

	namespace Charactor {

		abstract Charactor {

		}

		class CharactorParameter <<struct>> {
			
		}

		class PlayerCore {

		}

		class PlayerInput {

		}

		class PlayerMover {

		}

		class EnemyCore {

		}

		Charactor <|-- PlayerCore
		Charactor <|-- EnemyCore
		Charactor *-- CharactorParameter

		PlayerCore <-- PlayerInput
		PlayerCore <-- PlayerMover

		namespace EnemyAI {
			
			interface IEnemyAI {

			}

			class EnemyAIAttacker {

			}

			class EnemyAIShooter {

			}

			IEnemyAI <|.. EnemyAIAttacker
			IEnemyAI <|.. EnemyAIShooter

			RogueLike.Matsumoto.Charactor.EnemyCore *-- IEnemyAI
		}
	}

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

	namespace Attack {
		
		class CharactorAttacker <<struct>> {

		}

		class NonCharactorAttacker <<struct>> {

		}

		interface IAttacker {

		}

		IAttacker <|.. CharactorAttacker
		IAttacker <|.. NonCharactorAttacker

	}

}

namespace RogueLike.Katano {

	class LevelGenerator {

	}

}

namespace RogueLike.Chikazawa {

	namespace InputEventProvider {

		interface IInputEventProvider {
		
		}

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

		IInputEventProvider <|.. AllInputProvider
		IInputEventProvider <|.. PlayerInputProvider
		IInputEventProvider <|.. DebugInputProvider

		PlayerInputProvider *-- InputConfigData
		InputKeyboard <-- PlayerInputProvider
		InputController <-- PlayerInputProvider
	}
}

namespace RogueLike.Nishiwaki {

	namespace Item {

		interface IItem {

		}

		class Trap {

		}

		interface IWeapon {

		}

		class WeaponRanged {

		}

		class WeaponMelee {

		}

		IItem <|.. Trap
		IItem <|.. IWeapon
		IWeapon <|.. WeaponRanged
		IWeapon <|.. WeaponMelee

	}

	namespace Bullet {

		interface IBullet {

		}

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

		IBullet <|.. Bullet
		Bullet *-- BulletParameter
		Bullet <|-- BulletProjectile
		Bullet <|-- BulletLezer

		Bullet <-- BulletObject
		BulletObject <-- BulletObjectProvider

	}

}

namespace RogueLike.Takahashi { 

}

RogueLike.Matsumoto.Charactor.Charactor <-- RogueLike.Katano.LevelGenerator
RogueLike.Nishiwaki.Item.IItem <-- RogueLike.Katano.LevelGenerator

RogueLike.Matsumoto.Attack.IAttacker <-- RogueLike.Nishiwaki.Item.IWeapon
RogueLike.Matsumoto.Attack.IAttacker <-- RogueLike.Nishiwaki.Item.Trap
RogueLike.Nishiwaki.Item.WeaponRanged *-- RogueLike.Nishiwaki.Bullet.IBullet

RogueLike.Matsumoto.GameManagers.ObjectPooler <-- RogueLike.Nishiwaki.Bullet.BulletObjectProvider

RogueLike.Matsumoto.Charactor.PlayerInput <-- RogueLike.Chikazawa.InputEventProvider.IInputEventProvider

@enduml
```