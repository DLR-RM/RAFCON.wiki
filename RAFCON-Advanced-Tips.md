
# Do's and Don'ts:

General Design Rule: Layout state machines in a way, such that other developers can quickly get an overview of a what a state machine is doing. Similar to code, design them in a clear, sustainable way.

Specific rules:

* use meaningful names for your states => no abbreviations
* if possible the name of a state should be: verb + object; e.g.
    * `scan environment`
    * `grasp blue box`
    * `drill hole`
* don't use articles: e.g. `scan the environment`
* use prepositions  (e.g. `grasp object from table` and not `grasp object table`)
* don't use white spaces while saving libraries (RAFCON's default folder proposal during saving will be the root state name, where all white spaces are substituted by underscores)
* use white spaces in your names such that RAFCON can do no nice word wraps and display them in a reasonable size
* avoid overly lengthy states (tubes)
    * e.g. use meander layout for your states
    * or put states in several lines
    * or any other layout that uses both dimensions
    * don't have too many states in one hierarchy; we cannot give exact numbers but more than 20 states in one hierarchy are definitly too much
        * group states logically into multiple `HierarchyState`
        * this has several advantages:
            * data flows are not occluded by transitions that much => the screen space is much better used
            * states fit better into the screen
            * states fit better into a (often quadratic) LibraryState when "show content" is active
* one possibility to highlight states is to make important states bigger and less important ones smaller


# Towards Maximizing Development Efficiency

The following information gives you advice on how to increase your development efficiency with RAFCON.

* use several screens when your state machine becomes complex: RAFCON's side and bottom pane can be undocked and resized
* configuration to minimize loading times:
    * core_config.yaml:
        * LOAD_SM_WITH_CHECKS: false (this is much faster than setting this to true; if using RAFCON core only, state machines with 1,5k states can be loaded in less than 1 second)
        * NO_PROGRAMMATIC_CHANGE_OF_LIBRARY_STATES_PERFORMED: true (this will save a good third of the loading time of bigger state machines; only set this to true if you are not using dynamic state machine generation = on-the-fly state generation during state machine execution; currently this is only performed on AIMM).
        * use the pypy interpreter
    * gui_config.yaml:
        * MAX_VISIBLE_LIBRARY_HIERARCHY: 2 (if you click the show flag you can see one layer into library states; increasing this number will generate a lot more state(-element) models which is slow)
        * NO_FULLY_RECURSIVE_LIBRARY_MODEL: true (otherwise models for all states will be loaded, which is slow)
* use external editor (e.g. DEFAULT_EXTERNAL_EDITOR: pycharm.sh):
    * this is much faster for execution states > 3 locs!
    * also for the semantic data editor, the external editor can be used
* use shortcuts, especially for:
   * creating states
   * creating transitions
* make sure you know about the following features:
   * copy paste: for states + state elements
   * multi-select (using Ctrl or Shift): with this, you can re-position multiple states at the same time
   * multi-select-copy and paste (don't waste time copy and paste x times)
   * group and ungroup to insert or remove hierarchies quickly
   * substitute state (with another library)
   * select state and click 'open separately' (instead of searching it in the library tree)
   * state types can be changed directly (this preserves all external connections!)
   * the rendering of the data flow can be disabled (this is extremely relevant if a state becomes more complex!)
   * if you have problems with a state machine: bake it, create an issue, and attach it to the issue
   * if you press Ctrl will resize a state, the content is resized proportionally as well
* set AUTO_BACKUP_ENABLED: false; otherwise, the GUI will lag slightly in the auto back intervals
* don't save state machines with the "show" flag enabled, as this will generate a lot of state(-element) models when opening the state machine (which is slow); use the "show" flag for debugging and presentation
* when working on robots with a (possibly slow) Wifi connection:
    * develop on your local machine; using the VNC to develop online on a robot works but is really slow especially if a lot of processes are running on the robot


# State Machine Refactoring

One important approach is to think about your state machine structure layout at first and design it in a sustainable, scalable manner (todo provide example).

In case you still need to refactor the layout of your state machines, RAFCON offers some powerful refactoring features.
* moving a library: https://rafcon.readthedocs.io/en/latest/faq.html#how-to-handle-a-library-interface-change-of-a-library-used-in-a-bigger-state-machine
* Changing a Library Interface: https://rafcon.readthedocs.io/en/latest/faq.html#how-to-handle-a-library-interface-change-of-a-library-used-in-a-bigger-state-machine
* Changing Library Name: You can always just rename a library. The library name and the location where it is stored are not connected.
* Finding Library Usages: Right-click on the library that you would like to see the usages and click on "Find usages in libraries".
* Collaborating On Developing State Machines: https://rafcon.readthedocs.io/en/latest/faq.html#how-to-effectively-collaborate-on-creating-state-machines
