// Code your testbench here
// or browse Examples
`include "uvm_macros.svh"
import uvm_pkg::*;

class transaction extends uvm_sequence_item;

    `uvm_object_utils(transaction)

    rand bit [3:0] a;
    rand bit [3:0] b;

    function new(string name = "transaction");
        super.new(name);
    endfunction

endclass


module tb;

    transaction tr;

    initial begin

        tr = transaction::type_id::create("tr");

        repeat(5) begin

            if(tr.randomize())
                $display("a=%0d b=%0d", tr.a, tr.b);
            else
                $error("Randomization failed");

        end

    end

endmodule
