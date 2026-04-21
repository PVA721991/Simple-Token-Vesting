# Simple-Token-Vesting
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract SimpleTokenVesting {
    address public beneficiary;
    uint256 public startTime;
    uint256 public totalVested;
    uint256 public released;

    constructor(address _beneficiary, uint256 _totalAmount) {
        beneficiary = _beneficiary;
        startTime = block.timestamp;
        totalVested = _totalAmount;
    }

    function release() public {
        require(msg.sender == beneficiary, "Only beneficiary");
        uint256 vested = (block.timestamp - startTime) * totalVested / (365 days);
        uint256 toRelease = vested > totalVested ? totalVested - released : vested - released;
        require(toRelease > 0, "Nothing to release");
        released += toRelease;
        payable(beneficiary).transfer(toRelease); // Use ETH for demo, replace with token transfer in real
    }
}
