rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode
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



-   [[cBalancedBinaryTreeNode::$m_data]]


-   [[cBalancedBinaryTreeNode::$m_key]]


-   [[cBalancedBinaryTreeNode::$m_left]]


-   [[cBalancedBinaryTreeNode::$m_parent]]


-   [[cBalancedBinaryTreeNode::$m_right]]


-   [[cBalancedBinaryTreeNode::$m_version]]



## methods of class cBalancedBinaryTreeNode
-------


* [[cBalancedBinaryTreeNode::ClearData()]]



* [[cBalancedBinaryTreeNode::GetData()]]



* [[cBalancedBinaryTreeNode::GetKey()]]



* [[cBalancedBinaryTreeNode::GetLeft()]]



* [[cBalancedBinaryTreeNode::GetParent()]]



* [[cBalancedBinaryTreeNode::GetRight()]]



* [[cBalancedBinaryTreeNode::SetData()]]



* [[cBalancedBinaryTreeNode::SetKey()]]



* [[cBalancedBinaryTreeNode::SetLeft()]]



* [[cBalancedBinaryTreeNode::SetParent()]]



* [[cBalancedBinaryTreeNode::SetRight()]]



* [[cBalancedBinaryTreeNode::__construct()]]



* [[cBalancedBinaryTreeNode::__toString()]]


