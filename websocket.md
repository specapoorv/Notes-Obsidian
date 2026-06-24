auto node = rclcpp::Node::make_shared("ws_bridge_node");

this creates a node using rclcpp library and returns a shared pointer in std::shared_ptr 
this line is eqivalent to 

rclcpp::Node::SharedPtr node(new rclcpp::Node("ws_bridge_node"));

