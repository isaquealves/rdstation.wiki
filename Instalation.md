#Instalation

Install using composer:

> composer require isaquealves/rdstation 1.0.0

or

> composer require isaquealves/rdstation dev-master

or

> composer require isaquealves/rdstation dev-develop



#Example

    <?php

    namespace Example;

    use RDStation\RDStation;

    class RDStationConsumer
    {
        protected $rdstationClient;
        
        public function __construct($token, $privateToken)
        {
             $this->rdstationClient = new RDStation($token, $privateToken);
        }

        /**
         * You can set the page/event identifier here, using
         * 
         */
        public function setEventOrPageIdentifier($identifier)
        {

            $this->rdstationClient->setIdentifier($identifier);
            return $this
        }


        public function createNewLead($leadData)
        {

            $result = $rdstation->send(
               $leadData ,'conversions'
            );

            return $result;
        }


    }


    $leadData = [
        'name'  => 'Albert Einstein',
        'email' => 'albert@physics.com'
    ];

    $client = new RDStationConsumer('token_string', 'private_token_string');
    $result = $client
                ->setEventOrPageIdentifier('page_identifier')
                ->createNewLead($leadData);
    var_dump($result);