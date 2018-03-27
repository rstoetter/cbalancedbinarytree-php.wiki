rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode - of API Reference dev
-------


* Class name: cBalancedBinaryTreeNode
* Namespace: rstoetter\cbalancedbinarytree




## description

The class cBalancedBinaryTreeNode implements a single node in the balanced binary tree of the type cBalancedBinaryTree
The class cBalancedBinaryTreeNode keeps the data part in the member variable m_data, which normally is represented by a class, which
holds the data. Retrieve the data part with the method GetData( )
Normally you subclass your own class from cBalancedBinaryTreeNode, which will construct the Node with the data part

## Usage:

 ```php

 class cMyTreeData {

    // this class holds the data

     public $m_data_1 = '';
     public $m_data_2 = -1;

     function __construct( string $data_1, int $data_2 ){

         $this->m_data_1 = $data_1;
         $this->m_data_1 = $data_2;

     }   // function __construct( )

    public function GetKey( ) : string {

        // calculate the unique sort key of the Tree

        return "{$this->m_data_1}-{$this->m_data_2}";

    }   // function GetKey( )

    // other methods here

}  // class cMyTreeData

class cMyTreeNode extends \\rstoetter\\cbalancedbinarytree\\cBalancedBinaryTreeNode {

    function __construct( string $data_1, int $data_2 ){

            $obj_data = new cMyTreeData( $data_1, $data_2 );

            parent::__construct( $obj_data->GetKey( ), $obj_data );

    }   // function __construct( )

    public function __toString( ) : string {

        $ret = $this->_data->GetKey();

        return $ret;

    }   // function __toString( )

}   // class cMyTreeNode

 ```






## properties of class cBalancedBinaryTreeNode
----------



*   protected [cBalancedBinaryTreeNode::$m_data](dev-rstoetter-cbalancedbinarytree-cBalancedBinaryTreeNode::$m_data)




*   protected [cBalancedBinaryTreeNode::$m_key](dev-rstoetter-cbalancedbinarytree-cBalancedBinaryTreeNode::$m_key)




*   protected [cBalancedBinaryTreeNode::$m_left](dev-rstoetter-cbalancedbinarytree-cBalancedBinaryTreeNode::$m_left)




*   protected [cBalancedBinaryTreeNode::$m_parent](dev-rstoetter-cbalancedbinarytree-cBalancedBinaryTreeNode::$m_parent)




*   protected [cBalancedBinaryTreeNode::$m_right](dev-rstoetter-cbalancedbinarytree-cBalancedBinaryTreeNode::$m_right)




*   static  public [cBalancedBinaryTreeNode::$m_version](dev-rstoetter-cbalancedbinarytree-cBalancedBinaryTreeNode::$m_version)






## methods of class cBalancedBinaryTreeNode
-------


    * [cBalancedBinaryTreeNode::ClearData()](dev-rstoetter-cbalancedbinarytree-cBalancedBinaryTreeNode::ClearData())

    ```
      public  mixed rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode::ClearData()
```
    


    * [cBalancedBinaryTreeNode::GetData()](dev-rstoetter-cbalancedbinarytree-cBalancedBinaryTreeNode::GetData())

    ```
      public  \rstoetter\cbalancedbinarytree\the rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode::GetData()
```
    


    * [cBalancedBinaryTreeNode::GetKey()](dev-rstoetter-cbalancedbinarytree-cBalancedBinaryTreeNode::GetKey())

    ```
      public  \rstoetter\cbalancedbinarytree\the rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode::GetKey()
```
    


    * [cBalancedBinaryTreeNode::GetLeft()](dev-rstoetter-cbalancedbinarytree-cBalancedBinaryTreeNode::GetLeft())

    ```
      public  \rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode|null rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode::GetLeft()
```
    


    * [cBalancedBinaryTreeNode::GetParent()](dev-rstoetter-cbalancedbinarytree-cBalancedBinaryTreeNode::GetParent())

    ```
      public  \rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode|null rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode::GetParent()
```
    


    * [cBalancedBinaryTreeNode::GetRight()](dev-rstoetter-cbalancedbinarytree-cBalancedBinaryTreeNode::GetRight())

    ```
      public  \rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode|null rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode::GetRight()
```
    


    * [cBalancedBinaryTreeNode::SetData()](dev-rstoetter-cbalancedbinarytree-cBalancedBinaryTreeNode::SetData())

    ```
      public  mixed rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode::SetData($data)
```
    


    * [cBalancedBinaryTreeNode::SetKey()](dev-rstoetter-cbalancedbinarytree-cBalancedBinaryTreeNode::SetKey())

    ```
      public  mixed rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode::SetKey(\rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode|null $key)
```
    


    * [cBalancedBinaryTreeNode::SetLeft()](dev-rstoetter-cbalancedbinarytree-cBalancedBinaryTreeNode::SetLeft())

    ```
      public  mixed rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode::SetLeft(\rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode|null $left)
```
    


    * [cBalancedBinaryTreeNode::SetParent()](dev-rstoetter-cbalancedbinarytree-cBalancedBinaryTreeNode::SetParent())

    ```
      public  mixed rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode::SetParent(\rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode|null $parent)
```
    


    * [cBalancedBinaryTreeNode::SetRight()](dev-rstoetter-cbalancedbinarytree-cBalancedBinaryTreeNode::SetRight())

    ```
      public  mixed rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode::SetRight(\rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode|null $right)
```
    


    * [cBalancedBinaryTreeNode::__construct()](dev-rstoetter-cbalancedbinarytree-cBalancedBinaryTreeNode::__construct())

    ```
      public  \rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode::__construct($key, $data)
```
    


    * [cBalancedBinaryTreeNode::__toString()](dev-rstoetter-cbalancedbinarytree-cBalancedBinaryTreeNode::__toString())

    ```
      public  string rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode::__toString()
```
    

