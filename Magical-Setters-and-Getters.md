Another enhancement the Magic trait gives you is the ability to ensure setter and getter methods are called every time you set or get a value directly from a property outside of it's defining class, whether you use the setter/getter methods or not.

Consider this academic example of a user account on a platform like StackOverflow. You have an account with reputation points. There is an event to be called once the user gets to the next "level" and gains access to new features, and so other events can be fired, like emailing them or moderators etc. 

The mistake here is that the `$reputation` property has been set to public, allowing the events to be bypassed by mistake.

let's take a look at an example of this system being used correctly:

```php
require_once __DIR__ . '/vendor/autoload.php';

use Affinity4\Magic\Magic;

class User
{
// User Model
}

class UserAccount
{
    use Magic;

    public $reputation = 0;

    public $current_level = 0;

    public $onReputationChange = [];

    public $onLevelUp = [];

    public function setReputation(int $repuation)
    {
        $this->reputation = $reputation;

        $this->onReputationChange($reputation);
    }

    public function getReputation(): int
    {
        return $this->reputation;
    }

    public function setCurrentLevel($current_level)
    {
        if ($this->current_level <= ($current_level - 10)) { // every +10 points is a level up
            $this->onLevelUp($current_level);
        }
        
        $this->current_level = $current_level;
    }

    public function getCurrentLevel(): int
    {
        return $this->current_level;
    }
}

$User = new User;
$UserAccount = new UserAccount($User);

$UserAccount->onReputationChange[] = function() {
    //
};
```

```php
require_once __DIR__ . '/vendor/autoload.php';

use Affinity4\Magic\Magic;

/**
 * @property int $numberOfHighlanders
 * @property int $lifeforce
 */
class Highlander
{
    use Magic;

    /**
     * @var int
     */
    private $numberOfHighlanders = 10;

    /**
     * @var int
     */
    private $lifeforce = 10;

    /**
     * OnKill Event
     * 
     * @var array
     */
    public $onKill = [];

    public function say(string $say)
    {
        echo $say;
    }

    public function setNumberOfHighlanders(int $number_of_highlanders)
    {
        if ($number_of_highlanders > 1) {
            $this->say("There can be only 1!!!\n");
        }

        $this->numberOfHighlanders = $number_of_highlanders;
    }

    public function getNumberOfHighlanders(): int
    {
        return $this->numberOfHighlanders;
    }

    public function kills(\Highlander $Opponent)
    {
        $this->onKill($Opponent);
    }

    public function setLifeforce(int $lifeforce)
    {
        $this->lifeforce = $lifeforce;
    }

    public function getLifeforce()
    {
        return $this->lifeforce;
    }
}

$Highlander = new Highlander;
$Opponent = new Highlander;

$Highlander->onKill[] = function(\Highlander $Opponent) use ($Highlander)
{
    $Highlander->lifeforce += $Opponent->lifeforce; // Take you're opponents lifeforce;

    --$Highlander->numberOfHighlanders; // This will echo "There can be only one"
};

$Highlander->kills($Opponent);

echo "Lifeforce: {$Highlander->lifeforce}"; // Lifeforce: 20
```