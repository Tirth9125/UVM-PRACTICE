// Code your testbench here
// or browse Examples
`include "uvm_macros.svh"
import uvm_pkg::*;

class transaction extends uvm_sequence_item;

    `uvm_object_utils(transaction)

    rand bit [3:0] data;

    function new(string name = "transaction");
        super.new(name);
    endfunction

endclass


class my_sequence extends uvm_sequence #(transaction);

    `uvm_object_utils(my_sequence)

    transaction tr;

    function new(string name = "my_sequence");
        super.new(name);
    endfunction

    task body();

        repeat(5) begin

            tr = transaction::type_id::create("tr");

            start_item(tr);

            if(!tr.randomize())
                `uvm_fatal("SEQ", "Randomization failed")

            finish_item(tr);

        end

    endtask

endclass


class driver extends uvm_driver #(transaction);

    `uvm_component_utils(driver)

    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction

    task run_phase(uvm_phase phase);

        forever begin

            seq_item_port.get_next_item(req);

            $display("Received data = %0d", req.data);

            seq_item_port.item_done();

        end

    endtask

endclass


class my_test extends uvm_test;

    `uvm_component_utils(my_test)

    uvm_sequencer #(transaction) seqr;
    driver drv;
    my_sequence seq;

    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction

    function void build_phase(uvm_phase phase);

        super.build_phase(phase);

        seqr = new("seqr", this);

        drv = driver::type_id::create("drv", this);

    endfunction

    function void connect_phase(uvm_phase phase);

        drv.seq_item_port.connect(seqr.seq_item_export);

    endfunction

    task run_phase(uvm_phase phase);

        phase.raise_objection(this);

        seq = my_sequence::type_id::create("seq");

        seq.start(seqr);

        phase.drop_objection(this);

    endtask

endclass


module tb;

    initial begin

        run_test("my_test");

    end

endmodule
