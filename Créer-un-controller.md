La création d'un controller est relativement simple.
Voici la base pour notre Hello World traditionnel 

    <?php 
    class helloworldController extends Controller {
        public function index() {
            echo "Hello World";
        }
    }
    ?>

Noté bien, le __?>__ de la fin, n'est strictement pas obligatoire, dans certain cas, il est même conseillé d'omettre celui-ci.

Avez-vous remarqué que votre controller s'appel __helloworldController__ et qu'il étant __Controller__ ?
Le nom est toujours écrit en minuscule et secondé de __Controller__

La méthode index() est appelé lorsque le navigateur point sur __site.tld/helloworld__ et est obligatoire.
Voyons un nouvel exemple, nous allons dire bonjour de façon plus familière.

Ajouter dans __application/framework/Register.php__ la ligne suivante.
    
    Router::connect('helloworld/:qui', 'helloworld/qui:([0-9a-zA-Z]+)');

Son bût est de réécrire __helloworld/qui:Marcel__ en __helloworld/Marcel__ le paramèttre __qui__ est transmit par le __Router__ à __Request__ comme paramètre __params__ de type __array()__

Modifions notre __index()__ pour rendre cette hello world plus familiale :p 

    public function index(){
       $request = Request::getInstance();
        if (isset($request->params['qui'])) {
            echo "Hello " . clean($request->params['qui'], 'str');
        } else {
            echo "Hello World";
        }
    }

C'est un peu grossier comme controller, mais cette fois il dit Hello à Marcel et plus aux monde entier ^^

C'est le moment de commenter notre Router::connect('helloworld/:qui', 'helloworld/qui:([0-9a-zA-Z]+)'); histoire que celui-ci ne nous embête pas pour la suite.
Si rechargez la page, toujours avec "helloworld/Marcel", vous constaterez que celui-ci nous dit "Hello World" et non plus "Hello Marcel" et c'est bien le bût recherché xD

Ajoutons une méthode, __Marcel()__ par exemple

    public function Marcel(){
       echo "Bienvenue Marcel !";
    }

Déjà, ici il y a un truc pas logique, le nom de votre méthode doit être en minuscule, mais passons ce détail pour le moment. 
Si vous rechargez votre page "helloworld/Marcel" "Bienvenue Marcel !" apparaîtra, __Router__ a indiqué à __Dispatcher__ que l'adresse demandé est "helloworld/Marcel" et traduit en "controller/action", la méthode __Marcel__ étant existante, elle est chargé. Si ça n'avait pas été le cas, la méthode __index__ aurait été chargé à la place.