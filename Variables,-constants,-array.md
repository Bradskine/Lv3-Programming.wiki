        var TotalGridSize = 800;
        var gridSize = TotalGridSize / gridCount;
        var canvas, ctx;
        var onTrack = false;
        var onTower = false;
        var frameRate = 60;
        var difficulty = '';
        var recordRound =0;//toto
        window.onload = function () {
            // Store


           
    
            canvas = document.getElementById('gameCanvas');
            ctx = canvas.getContext('2d');
            // resizeCanvas();
            document.addEventListener('keydown', keyPressed); // sets the event for the keypressed func 
            document.addEventListener('keyup', keyReleased); // sets the event for the keyreleased func 
            canvas.addEventListener("mousedown",mouseDown), 

          

            setInterval(mainloop, 1000 / frameRate);



        } // end of onloead function()

        var playerStats = [['']];
        var cursureTimer = frameRate*1.2; // tiemr to make the cursure evenly go up
        var cTimer = frameRate*1;
            var attempt = 0;
    const R_KEY = 82;
    const SHIFT_KEY = 16;
    const ENTER_KEY = 13;
    const BACKSPACE_KEY = 8;

    var rKeyPressed = false;
            var shiftKeyPressed = false;


        
    
        var track2 = [1,1,1,1,1,1,1,1,1,1,2,1,2,2,2,3,3,3,3,0,3,0,0,0,0,0,3,3,3,3,3,0,0,0,0,0,1,1,1,1,1,1,1,0,0,0,0,0,3,3,3,3,3,3,3,2,2,2,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,2,2,3,3,4,4,0,0,1,1,2,2,3,3,2,2,2,2,2,2,2,
            2,2,2,1,1,1,2,2,2,1,1,1,2,2,2,1,1,1,2,2,2,1,1,1,2];
 


        var currentTrack = '';
        var currentTrackXY = '';
        var gameActive = false; // to set the track when the game begins
        var lostGame = false;
        var gameStart = true;
        var gameWon = false;
        var newRecord = false;
        var difScreenActive = false;
        var gameRun = false;
        var nameScreenActive = true;

        // info variables
        var lifes = 0;
        var easyLifes = 150;
        var medLifes = 100;
        var hardLifes = 30;
        var time = 0;
        var round = 1;
        var maxRound = 0;

        var money = 0;
        var outOfMoney = 0;
       var  moneyPerRound= 100;
        var aCS = false; //all Circles Spawned (for level) so I can chceck when all circle killed to start next round

        //towerMenu variables and upgrade variablse
        var towerMenuActive = false;
        var upgradeMenuActive = false;
        var targetingActive = '';
        var targetingList = ['1st', 'strong', 'last'];
        var upgradeLength = 6;
        var targetingWidth = 0;
        var upgrading = '';
        var rangeCircleRadius = 0; //range of dicrle to be drawn over upgrade menu so players can see range
        var rangeCircleX = 0;
        var rangeCircleY = 0;
        var rCircleTime = 3000; // when adding a tower this is how long it shows range circle for
        var soldierAct = false;
        var towerActive = '';
        var grenadeTimer = 7;
        var grenadeMaxHit = 200;
        var grenadePopPower = 6;
        var grenadeShellsPopPower = 14;
        var explosionRadius = gridSize * 4;
        var explosionDamage = 0.3;
        var iceMakerAct = false;
        var sniperOrginalAct = false;
        var fireBWaterGAct = false;
        var fireWaterShotAct = 'crimson';
        var acidPitCd = 1000;
        var acidPitColor = 'green';
        var acidCount = 100;
        var fireEffect = [frameRate * 2, 'fireEffect', 1, 2]; //burn timer,effect name, popPower, burnsLeft/count;
        var fireEffectDamage = 1;
        var acidTimer = 40;
        var acidEffectDamage = 1;
        var waterEffect = [5, 'water', 10000, 0]; // bounce count, effect name, range
        var fireEffect2 = [frameRate * 0.3, 'fireEffect2', 2, 5]; //burn timer,effect name, popPower, burnsLeft/count;
        var fireEffect2Damage = 2;
        var waterEffect2 = [25, 'water', 10000, 0]; // bounce count, effect name, range
        var acidEffect = [frameRate * 0.13, 'acidEffect', 1, 12];
        var randomDiceAct = false;
        var dice1Img = new Image();
        dice1Img.src = 'Img/dice1.png';
        var bullet1 = new Image();
        bullet1.src = 'Img/bullet1.png';
        var dice2Img = new Image();
        dice2Img.src = 'Img/dice2.png';
        var bullet2 = new Image();
        bullet2.src = 'Img/bullet2.png';
        var dice3Img = new Image();
        dice3Img.src = 'Img/dice3.png';
        var bullet3 = new Image();
        bullet3.src = 'Img/bullet3.png';
        var dice4Img = new Image();
        dice4Img.src = 'Img/dice4.png';
        var bullet4 = new Image();
        bullet4.src = 'Img/bullet4.png';
        var dice5Img = new Image();
        dice5Img.src = 'Img/dice5.png';
        var bullet5 = new Image();
        bullet5.src = 'Img/bullet5.png';
        var dice6Img = new Image();
        dice6Img.src = 'Img/dice6.png';
        var bullet6 = new Image();
        bullet6.src = 'Img/bullet6.png';
        var bgImg = new Image();
        bgImg.src = 'Img/bgimg.png';
        var nameScreenImg = new Image();
        nameScreenImg.src = 'Img/nameScreen.png'
        var difImg = new Image();
        difImg.src = 'Img/dif.png';
        var easyHoverDif = new Image();
        easyHoverDif.src = 'Img/easyHoverDif.png';
        var medHoverDif = new Image();
        medHoverDif.src = 'Img/medHoverDif.png';
        var hardHoverDif = new Image();
        hardHoverDif.src = 'Img/hardHoverDif.png';
        var fwImg = new Image();
        fwImg.src = 'Img/fwImg.png';
        var gameLost = new Image();
        gameLost.src = 'Img/gameLost.png';
        var gameOver = new Image();
        gameOver.src = 'Img/gameOver.png';
        var leftArrow = new Image();
        leftArrow.src = 'Img/leftArrow.png';
        var rightArrow = new Image();
        rightArrow.src = 'Img/rightArrow.png';

        var upGsActive = [0, 0];
        var tMenuX = 0; //actual menu xps
        var tMenuY = 0; //actual menu ypos
        var tMenuSquareX = 0;
        var tMenuSquareY = 0;
        var tMenuGridX = 0; //grid point of Menu xpos
        var tMenuGridY = 0; //grid poing of Menu Yposs

        var towerNames = ['soldierCost250$', 'iceMakerCost350$', 'sniperOrginalCost1100$', 'fireBWaterGCost500$',
            'randomDiceCost1000$'
        ];

        var twrNames = ['soldier', 'iceMaker', 'sniperOrginal', 'fireBWaterG',
            'randomDice'
        ];



        var soldierUpgradeNames = [
            'attackSpeedxTwo100$',
            'smallMachineGun200$',
            'assaultRifle300$',
            'MInigun2000$',
            'Maxed',
            'range40$',
            'ShotGun150$',
            'grenade4000$',
            'greandeShells20000$',
            'Maxed',
        ];
        var iceMakerUpgradeNames = [
            'attackSpeed20$',
            'betterSlow20$',
            'ExtraPopPower500$',
            'CanPopMoabs15000$',
            'Maxed',
            'longerSlow120$',
            'towerPierce200$',
            'giantSnowBall2000$',
            'biggerSnowBall3000$',
            'Maxed'
        ];
        var sniperOrginalUpgradeNames = [ // need to make all of them the same length
            'pierce20$',
            'dblMoabDamage200$',
            'Mega Pierce2000$',
            'Maxed',
            'attackspeed20$',
            'more Attackspeed20$$',
            'semiAutoSniper20000$',
            'Maxed'
        ];
        var fireBWaterGUpgradeNames = [
            'betterWater430$',
            'greenAcid2000$',
            'maxed',
            'betterFire200$',
            'moreattackspeed300',
            'Maxed'
        ];
        var randomDiceUpgradeNames = [
            'extraPopPower40$',
            'ByeOnes&Twos800$',
            'tripleMoabDamage2000$',
            'Maxed',
            'critChance40$',
            'chnaceToOneShot3500$',
            'MassiveShotChanc20000$',
            'Maxed'
        ];


     
        //tower vareiabels
        var Towers = [];
        var towerCount = towerNames.length;
        var towerWidth = 9.7;
        var upgradeWidth = 7;
        var tFontS = gridSize * 2.5 / 3;
        var tColor = 'white';
        var tFont = 'px Ariel';
        //projectile variables
        var Projectiles = [];
        var projectileId = 0;

        

        //trap variables

        //tower common variables
        //var tower = [attackSpeedvariable/attackspeedconstant/perice/range/damdge/borderColor/bulletSpeed/bulletSize/bulletCOlor/targeting,popPower,/timerofeffect/effect]
        var soldier = [0.5, 2, 1, gridSize * 2.5, 1, 'brown', gridSize / 10, gridSize * 0.14, 'brown',
            '1st', 1, [0, 'none']
        ];
        var iceMaker = [0.6, 2, 1, gridSize * 3, 1, 'lightGrey', gridSize / 4, gridSize * 0.2, 'white', 'strong', 0, [
            frameRate * 1, 'slow'
        ]];
        var sniperOrginal = [0.7, 2, 1, TotalGridSize * 10, 1, 'black', gridSize / 7, gridSize * 0.1, 'white', '1st', 1,
            [0, 'none']
        ];
        var fireBWaterG = [0.4, 2, 1, gridSize * 10, 1, 'fwImg', gridSize / 18, gridSize * 0.3, 'crimson', '1st', 1,
            JSON.parse(JSON.stringify(waterEffect))
        ];
        

        var randomDice = [1, 2, 1, 1, 1, dice6Img, gridSize / 20, gridSize * 0.4, 'purple', '1st', 1, [frameRate*3.4,'roll',1,1, (Math.floor(Math.random() * 12 + 6)),frameRate*15]];     

        var randomDiceRange = gridSize * 6 // range 

            //regen variabnles can make hard mode very hard lol
        var regenDupeCount = 1;
        var regenSpeed = 2 * frameRate;
    

        //basic soldier wiht upgrading gun/weopons alot of attack speed/maching gun
        // var IceMaker;  //te3ir 1 shoots ice ball tier 2 ball explodes to hsards                             3,6,total*10,4,3
        //teirr 3 more shards  teir 4 bigger ball to little ball to lots of shardes teir 5abality ice ball
        //rolls down track killing every baloon and half of moab; work();
        // sniper shot with perice
        //presedtion gaurds 
       
        // track variables
        var trackWidth = gridSize;
        var trackL = '';
        var gridAmount = '';
        var gridDirection = '';
        var xa = 0; //xa and ya used for track cooradanets
        var ya = TotalGridSize / 2 + 2 * gridSize - gridSize / 2;
        var xa2 = 0; //the 2nd one is for starting x,y
        var ya2 = TotalGridSize / 2 + 2 * gridSize - gridSize / 2;


        //track variables
        var Circles = [];
        
        var circleId = [0];
        var size = 3; ///rbe is red ballon equivelent / damdge
        //var circleEG = [x,y,radius,colo,bordersize,birdercolor,speed,nextCoornenant,coardNumber,rbe,health]
        var redSpeed = gridSize / 50;
        var healthScaling = 1;

        var redSize = gridSize / 5; // /5
        var redBorderS = gridSize / 15;

        // https://bloons.fandom.com/wiki/Bloons_TD_6_Bloons_Stats
        var nextCircle = [
            ['rgb(255,0,0,1)', [1, 0]],
            ['rgb(11,196,255,1)', [1, 'red']],
            ['rgb(0,155,0,1)', [1, 'blue']],
            ['rgb(255,255,1)', [1, 'green']],
            ['rgb(255,182,194,1)', [1, 'yellow']],
            ['rgb(0,0,0,1)', [2, 'pink']],
            ['rgb(28,0,128,1)', [2, 'pink']],
            ['rgb(255,255,255,1)', [2, 'pink']],
            ['rgb(105,105,105,1)', [2, 'black']],
            ['rgb(0,1,0,1)', [2, 'black']],
            ['rgb(255,255,0,1)', [2, 'zebra']],
            ['rgb(100,65,54,1)', [2, 'rainbow']],
            ['rgb(1, 196, 255)', [4, 'ceramic']],
            ['rgb(255,1,0,1)', [4, 'moab']],
            ['rgb(0,0,1,1)', [4, 'bfb']],
            ['rgb(6,6,7,1)', [4, 'ceramic']],
            ['rgb(254,182,195,1)', [2, 'zomg']]
        ];   

            var nextRegen = [
            ['rgb(6,6,7,1)',[regenDupeCount,'bad']],
            ['rgb(0,0,1,1)',[regenDupeCount,'bad']],
            ['rgb(255,1,0,1)',[regenDupeCount,'zomg']],
            ['rgb(1, 196, 255)',[regenDupeCount,'bfb']],
            ['rgb(100,65,54,1)',[regenDupeCount,'moab']],
            ['rgb(255,255,0,1)',[regenDupeCount,'ceramic']],
            ['rgb(0,1,0,1)',[regenDupeCount,'rainbow']],
            ['rgb(0,0,0,1)',[regenDupeCount,'zebra']],
            ['rgb(255,182,194,1)',[regenDupeCount,'black']],
            ['rgb(255,255,1)', [regenDupeCount, 'pink']],
            ['rgb(0,155,0,1)', [regenDupeCount, 'yellow']],
            ['rgb(11,196,255,1)', [regenDupeCount, 'green']],
            ['rgb(255,0,0,1)', [regenDupeCount, 'blue']],
        ]

        var redCircle = [xa2, ya2, redSize, 'rgb(255,0,0,1)', redBorderS, 'rgb(255,255,255,1)', redSpeed * 1, 0, 0, 1, 1];
        var blueCircle = [xa2, ya2, redSize, 'rgb(11,196,255,1)', redBorderS, 'rgb(255,255,255,1)', redSpeed * 1.4, 0, 0, 2,
            1
        ];
        var greenCircle = [xa2, ya2, redSize, 'rgb(0,155,0,1)', redBorderS, 'rgb(255,255,255,1)', redSpeed * 1.8, 0, 0, 3, 1];
        var yellowCircle = [xa2, ya2, redSize, 'rgb(255,255,1)', redBorderS, 'rgb(255,255,255,1)', redSpeed * 3.2, 0, 0, 4,
            1
        ];
        var pinkCircle = [xa2, ya2, redSize, 'rgb(255,182,194,1)', redBorderS, 'rgb(255,255,255,1)', redSpeed * 3.5, 0, 0, 5,
            1
        ];

        var blackCircle = [xa2, ya2, redSize / 2, 'rgb(0,0,0,1)', redBorderS, 'rgb(255,255,255,1)', redSpeed * 1.8, 0, 0, 11,
            1
        ];

        var whiteCircle = [xa2, ya2, redSize / 3 * 2, 'rgb(255,255,255,1)', redBorderS, 'rgb(0,0,0,1)', redSpeed * 2, 0,
            0,
            11, 1
        ];

        var leadCircle = [xa2, ya2, redSize, 'rgb(105,105,105,1)', redBorderS, 'rgb(0,0,0,1)', redSpeed, 0, 0, 23, 1];

        var zebraCircle = [xa2, ya2, redSize / 2.2, 'rgb(0,1,0,1)', redBorderS * 14, 'rgb(255,255,255,1)', redSpeed *
            1.8,
            0,
            0, 23, 1
        ];
        var rainbowCircle = [xa2, ya2, redSize / 1.8, 'rgb(255,255,0,1)', redBorderS * 10, 'rgb(28,0,128,1)', redSpeed *
            2.2,
            0, 0, 47, 1
        ];
        var ceramicCircle = [xa2, ya2, redSize, 'rgb(100,65,54,1)', redBorderS, 'rgb(255,255,255,1)', redSpeed * 2.5, 0,
            0,
            104, 10
        ];
        var moabCircle = [xa2, ya2, redSize * 8, 'rgb(1, 196, 255)', redBorderS, 'rgb(255,255,255,1)', redSpeed, 0, 0,
            616,100
        ];
        var bfbCircle = [xa2, ya2, redSize * 15, 'rgb(255,1,0,1)', redBorderS, 'rgb(255,255,255,1)', redSpeed * 0.25, 0,
            0,
            3164, 700
        ];
        var zomgCircle = [xa2, ya2, redSize * 18, 'rgb(0,0,1,1)', redBorderS, 'rgb(255,255,255,1)', redSpeed * 0.18, 0,
            0,
            16656, 4000
        ];
        var ddtCircle = [xa2, ya2, redSize * 5, 'rgb(6,6,7,1)', redBorderS, 'rgb(105,105,105,1)', redSpeed * 2.75, 0, 0,
            816, 400 
        ];
        var badCircle = [xa2, ya2, redSize * 25, 'rgb(254,182,195,1)', redBorderS, 'rgb(255,182,195,1)', redSpeed *
            0.18, 0,
            0, 55760, 28000
        ];



        var nextCircleNames = [
            ['red', [1, 0]],
            ['blue', [1, 'red']],
            ['green', [1, 'blue']],
            ['yellow', [1, 'green']],
            ['pink', [1, 'yellow']],
            ['black', [2, 'pink']],
            ['purple', [2, 'pink']],
            ['white', [2, 'pink']],
            ['lead', [2, 'black']],
            ['zebra', [2, 'black']],
            ['rainbow', [2, 'zebra']],
            ['ceramic', [2, 'rainbow']],
            ['moab', [4, 'ceramic']],
            ['bfb', [4, 'moab']],
            ['zomg', [4, 'bfb']],
            ['dtd', [4, 'ceramic']],
            ['bad', [2, 'zomg']]
        ];

        //game speedd variables
        var timeing =0.5; // dealy at start og game before starting
        var delayTimer = 4; // delayTimer is delay between levels
        var timeCounter = 0;
        var nextCircleName = '';
        var gameSpeed = 1 * redSpeed/frameRate;
