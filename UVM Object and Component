// Code your testbench here
// or browse Examples
`include "uvm_macros.svh"
import uvm_pkg::*;

class transaction extends uvm_object;

    function new(string name = "transaction");
        super.new(name);
    endfunction

endclass


class driver extends uvm_component;

    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction

endclass


module tb;

    transaction tr;
    driver drv;

    initial begin

        tr = new("tr");
        drv = new("drv", null);

        $display("Object = %s", tr.get_name());
        $display("Component = %s", drv.get_name());

    end

endmodule
