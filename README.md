# IncrementBy.sol
IncrementBy.sol
pragma solidity ^0.8.20;
contract IncrementBy {
    uint public value;

    function increase(uint x) public {
        value += x;
    }
}
