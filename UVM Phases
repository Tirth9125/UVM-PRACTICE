// Code your testbench here
// or browse Examples
`include "uvm_macros.svh"
import uvm_pkg::*;

class my_test extends uvm_test;

    `uvm_component_utils(my_test)

    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction

    function void build_phase(uvm_phase phase);

        super.build_phase(phase);

        `uvm_info("TEST", "Build phase", UVM_LOW)

    endfunction

    function void connect_phase(uvm_phase phase);

        super.connect_phase(phase);

        `uvm_info("TEST", "Connect phase", UVM_LOW)

    endfunction

    task run_phase(uvm_phase phase);

        phase.raise_objection(this);

        `uvm_info("TEST", "Run phase", UVM_LOW)

        #10;

        phase.drop_objection(this);

    endtask

    function void report_phase(uvm_phase phase);

        `uvm_info("TEST", "Report phase", UVM_LOW)

    endfunction

endclass


module tb;

    initial begin

        run_test("my_test");

    end

endmodule
