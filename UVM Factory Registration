// Code your testbench here
// or browse Examples
`include "uvm_macros.svh"
import uvm_pkg::*;

class transaction extends uvm_object;

    `uvm_object_utils(transaction)

    int data;

    function new(string name = "transaction");
        super.new(name);
    endfunction

endclass


module tb;

    transaction tr;

    initial begin

        tr = transaction::type_id::create("tr");

        tr.data = 10;

        $display("Data = %0d", tr.data);

    end

endmodule
